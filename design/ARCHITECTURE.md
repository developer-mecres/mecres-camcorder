# Architecture: Mecres Camcorder for Android (`com.mecres.camcorder`)

Mecres LLC. Design only, 2026-12-23. Status: draft for owner review.

**What it does:** press one big button, record a video, and the app puts it on the user's own YouTube channel. The video never enters the phone's gallery, so Google Photos does not back it up.

**Who it is for:** adults, especially parents, seniors and people who are not comfortable with technology.

Marks used below: **[V]** checked against official docs on 2026-12-23 (links in section 19). **[LIVE]** a behaviour we rely on that must be proven on real devices or the real API before we build on it (house rule: "verify live, never trust docs").

## 1. Main decisions

| # | Decision | Why |
|---|---|---|
| D1 | The app talks straight to YouTube. No Mecres backend in v1. | Videos and tokens never reach us. Least risk, cost and delay. |
| D2 | Recordings live in `noBackupFilesDir/recordings/`. | App-private, invisible to MediaStore, and always excluded from Auto Backup and device transfer **[V]**. |
| D3 | A database row is written before the camera starts, and every step is a saved state. | The app can be killed at any moment and recover. |
| D4 | Every upload job is permanently tied to one channel. The channel is checked again before any byte is sent. | A video can never go to the wrong account. |
| D5 | The local file is deleted only after YouTube reports processing succeeded, and we ask again just before deleting. | "Upload accepted" is not proof that the video is playable. |
| D6 | Voice and tones finish before the microphone opens, and "stopped" plays only after it closes. | Prompts cannot be in the recording. |
| D7 | Ask for `youtube.upload` and `youtube.readonly` only. | Upload scope alone cannot read processing status **[V]**. We ask for nothing that can edit or delete. |
| D8 | Adults-only, not child-directed. | YouTube does not allow uploads from child-directed clients **[V]**. |
| D9 | We never promise a warning at uninstall. We warn before it, and offer a "Before you uninstall" screen. | Android runs none of our code when the app is removed **[V]** (section 11.1). |
| D10 | "Silence calls while recording" uses our own Do Not Disturb rule. Off by default. No phone permissions. | The user's own DND settings are never changed on Android 10+, so there is nothing to restore there except our own rule (section 5.7). |
| D11 | The repo is public. No key, token or DSN is ever committed. | Build-time values only (section 16.1). |

**The biggest launch risk is quota.** Google allows 100 uploads a day by default for the whole app, all users together **[V]**. At two videos each, 50 active users would use it up. Section 8 covers this.

## 2. Google rules that shape the product

| Rule | Effect on the design |
|---|---|
| Any screen where users click "upload" must show a set notice linking to the YouTube Terms and Community Guidelines, in every supported language **[V]** | Shown on every screen with an upload button: auto-upload consent, review card, Upload or Retry in the gallery, and "Upload to this account instead". Exact text (API Terms 9.1): "By clicking 'upload,' you certify that the content you are uploading complies with the YouTube Terms of Service (including the YouTube Community Guidelines) at http://m.youtube.com/terms. Please be sure not to violate others' copyright or privacy rights." It is a legal string: translators may not change its meaning. The button must say "Upload". |
| Uploads need prior, specific, express consent **[V]** | Auto-upload is a clear choice during setup, never a hidden default. |
| Users must be able to set title, description and privacy **[V]** | All three are on the review card, filled in for them. |
| Users must be able to mark a video Made for Kids before upload, or be told to do it on YouTube desktop **[V]** | We ask once in setup (nothing preselected) and show the answer on every review card, where it can be changed. Auto-upload cannot be on without an answer, because the user may leave before the card is used. Many of our users film children, so the text explains that "Made for Kids" means the audience, not who is in the video. |
| If `privacyStatus` is left out, the video is public **[V]** | The field is non-null in our code. A request without it cannot be built. |
| Unverified projects are no longer forced to private (2026-11-02) **[V]** | Unlisted and public work without an audit, inside the default quota. The channel's own settings may still force private, so we show the privacy YouTube returns, not the one we asked for. |
| `notifySubscribers` defaults to true **[V]** | We send `false`. A family clip should not alert subscribers. |
| `hasPaidProductPlacement` no longer defaults to false (2026-11-16) **[V]** | We leave it unset and do not declare anything for the user. |
| API data must be refreshed or deleted within 30 days. After disconnecting in the app, delete within 7 days and revoke the token right away **[V]** | Refresh worker and sign-out purge (sections 9 and 10). |
| One API project per client **[V]** | Do not split users across projects to get more quota. |
| Privacy policy must be accepted before use, always reachable, and link to Google's policy and Google's security settings page **[V]** | First onboarding screen, and in Settings. |
| OAuth verification is required. Until then a warning screen appears and there is a 100-user cap **[V]** | Needs a verified domain, home page, privacy policy and an English demo video. Google says up to 10 days, and questions can pause it. |

## 3. Modules

Kotlin, Compose, coroutines. One Gradle build, one-way dependencies: `app` → `feature` → `domain` ← `data/platform`. Features never depend on each other.

```
:app                    navigation, dependency injection, startup recovery, manifest
:feature:onboarding     slides, speaker button, consent, sign-in, defaults
:feature:record         camera screen, countdown, recording UI, review card
:feature:gallery        grid, player, share
:feature:settings       account, defaults, voice, language, privacy, support entry
:domain                 pure Kotlin: models, state machines, policies, interfaces. No Android imports.
:data:store             Room, DataStore, file vault, encrypted fields
:data:youtube           auth, YouTube REST client, resumable upload protocol
:platform:capture       CameraX wrapper, storage and call monitors
                        quality and ratio detection, CallSilencer (Do Not Disturb rule)
:platform:transfer      upload engine and its Android hosts (jobs, workers), notifications
:platform:voice         VoicePrompts implementation (designed separately), tone generator
:platform:telemetry     Sentry and PostHog behind one interface, scrubbing, opt-out
:support                Help & support menu, locked-down WebView
:designsystem           theme and components, right-to-left support, large text
```

| Choice | Reason |
|---|---|
| **CameraX 1.7.0** (stable) **[V]** | Works across many devices. Since 1.6 it uses the Media3 muxer, and the release notes say data survives an app crash while recording **[V][LIVE]**. |
| **Room** | We need transactions and compare-and-set updates across recordings and jobs. DataStore cannot do that. Settings use DataStore. |
| **WorkManager + JobScheduler** | WorkManager handles automatic and background work. User-initiated data transfer (UIDT) jobs suit a tapped "Upload" on Android 14+, but have no Jetpack wrapper **[V]**. |
| **OkHttp, hand-written REST client** | We use four endpoints. The Google Java client is large and hides the resumable protocol we must control. |
| **Media3 ExoPlayer** | Local playback. |
| **AuthorizationClient** (Play services) | Google's recommended way to get scopes. No refresh token is stored by us **[V]**. |
| **minSdk 26** | Older phones are common in this audience. Android 26 to 33 uses the WorkManager path. The shared `:core` module needs 33, so we copy the few helpers we need and record why. |

The new repo reuses the `:designsystem` ideas (`DsText`, layout matrix tests). Whether to publish it as a library or copy it is open decision O9.

## 4. Key interfaces (`:domain`)

```kotlin
interface RecordingController {
    val state: StateFlow<RecordingState>
    fun start(request: RecordRequest)     // ignored unless Ready
    fun stop(reason: StopReason)          // safe to call many times
    fun cancelCountdown()
}

interface CaptureCapabilities {
    /** Only combinations this camera can really bind. Never empty on a working camera. */
    suspend fun options(lens: Lens): List<CaptureOption>   // quality (HD, FHD, UHD) x ratio (R16_9, R4_3)
}

interface CallSilencer {                  // section 5.7. Failure never blocks recording.
    val status: StateFlow<SilenceStatus>  // Off, NeedsAccess, RuleDisabled, Idle, Active, Failed
    suspend fun arm(id: RecordingId): ArmResult   // returns within 500 ms
    suspend fun release(id: RecordingId)          // safe to call many times
    suspend fun recoverIfStale()                  // every process start, boot and watchdog alarm
}

interface VideoVault {                    // the only code that touches video files
    suspend fun allocate(id: RecordingId): VaultFile
    suspend fun inspect(id: RecordingId): FileHealth   // Playable, Damaged, Empty, Missing
    suspend fun delete(id: RecordingId, permit: DeletePermit)
    fun freeBytes(): Long
}

interface AccountManager {
    val active: StateFlow<ActiveAccount?>              // includes the binding key
    suspend fun connect(host: AuthHost): ConnectResult // Connected, NoChannel, ScopeDenied, Cancelled, Offline
    suspend fun signOut(): SignOutResult
    suspend fun token(expected: AccountBinding): TokenResult  // Token, NeedsUser, Offline, Mismatch
}

interface YouTubeGateway {
    suspend fun myChannel(t: Token): ApiResult<ChannelInfo>
    suspend fun openSession(t: Token, meta: UploadMetadata, file: FileFacts): ApiResult<SessionUri>
    suspend fun sessionOffset(t: Token, s: SessionUri, total: Long): ApiResult<SessionProgress>
    suspend fun sendChunk(t: Token, s: SessionUri, range: LongRange, src: ChunkSource): ApiResult<SessionProgress>
    suspend fun videoStatus(t: Token, ids: List<VideoId>): ApiResult<List<VideoReport>>
    suspend fun recentUploads(t: Token): ApiResult<List<VideoReport>>   // used only for reconciliation
}

interface UploadQueue {
    fun observe(): Flow<List<UploadJob>>
    suspend fun enqueue(id: RecordingId, meta: UploadMetadata, trigger: Trigger) // UserTap or Auto
    suspend fun cancel(id: JobId)
    suspend fun retry(id: JobId)
}

/** Voice delivery is designed separately. This is the whole contract. */
interface VoicePrompts {
    /** Picks clip, phone voice or nothing. Never blocks longer than [timeoutMs], never downloads, never waits for the
     *  phone's voice engine to start (that is warmed up at launch). Unavailable makes the caller use tones. */
    suspend fun prepare(cue: Cue, locale: Locale, timeoutMs: Long = 300): PrepareResult
    /** Returns only when the sound has left the speaker: Completed, Cancelled or Failed.
     *  RECORDING_COUNTDOWN is four clips in order (rec_intro, n3, n2, n1). onMark fires as each number starts. */
    suspend fun playToEnd(cue: Cue, onMark: (CountMark) -> Unit = {}): PlayResult
    fun stopNow()
    val status: StateFlow<VoicePackStatus>     // Ready, Downloading, NotDownloaded, Failed
}
enum class Cue { RECORDING_COUNTDOWN, RECORDING_STOPPED, SLIDE_1, SLIDE_2, SLIDE_3, SETUP_PRIVACY, SETUP_PERMISSIONS,
                 SETUP_SIGN_IN, SETUP_VISIBILITY, SETUP_AUTO_UPLOAD, SETUP_MADE_FOR_KIDS, SETUP_DELETE_LOCAL, SETUP_TEST }
// Each cue maps to phrase IDs in LOCALIZATION-AND-VOICE.md section 3. A test checks that none is missing.

interface Telemetry { fun event(e: AppEvent); fun error(e: AppError) }   // typed, no free-text values
```

`DeletePermit` can only be created by `DeletionPolicy` or by an explicit user delete, so no other code can remove a video by accident. Voice packs need `CountMark` timings so the 3-2-1 on screen matches the voice.

## 5. Recording

### 5.1 State machine

```
Idle ─► Preparing ─► Ready ─► Countdown ─► Starting ─► Recording ─► Finalizing ─► Saved ─► Ready
            │                     │            │            │             │
            └► Blocked(reason)    └► Ready     └► Failed    └─(any stop)  └► Damaged / Failed
```

| State | Screen | What happens |
|---|---|---|
| Preparing | Camera preview, button disabled | Check permissions, free space, active call. Bind camera. Load the prompt. |
| Ready | White ring, camera icon, "Tap to record" | |
| Countdown | Very large 3, 2, 1. Button becomes "Cancel". | Voice or tones play. The microphone is not open. |
| Starting | "Starting…", Stop works | Row inserted, `recorder.start()` called. Stop here is honoured, not dropped. No bytes within 5 s: stop, "Recording did not start. Try again.", vibration, never the "stopped" voice. |
| Recording | Full red border, blinking red dot, "RECORDING" text, running timer, button becomes a large red **square** labelled "Stop" | Shown only after CameraX reports Start **and** the first status with bytes above zero. Never shown on a guess. |
| Finalizing | "Saving…", timer frozen, no red | Wait for the Finalize event. |
| Saved | Green tick, review card | "Recording stopped" plays. |

The state is shown by shape, text, colour and motion together, so it works for colour-blind users. With "remove animations" on, the dot stays solid. The timer uses CameraX's recorded duration, not a wall clock, so it proves that frames are being written.

### 5.2 Keeping prompts out of the recording

```
tap ─ prepare prompt ─ get audio focus ─ play "Recording starting 3 2 1" ─ wait until played out
    ─ guard gap (arm call silence, if on) ─ recorder.start() ─ [Start + bytes > 0] ─ UI shows RECORDING      (silence from here)
tap Stop ─ UI shows Saving ─ recording.stop() ─ [Finalize] ─ release call silence ─ play "Recording stopped"
```

- **Only `Completed` or `Failed` leads to recording.** `Cancelled` (Cancel, Back, a call, leaving the app) returns to Ready. Each countdown has its own number, so a late result from an old one is ignored.
- **The voice can never block recording.** If the countdown has not ended after 8 s: `stopNow()`, guard gap, one tone, guard gap, start.
- **Playback end** means the audio has actually left the speaker, not that the file was handed to the player.
- **Guard gap:** 250 ms on the phone speaker. Prompts are routed to the built-in speaker even when Bluetooth is connected, because Bluetooth can lag by several hundred milliseconds. If routing is refused, use 800 ms **[LIVE]**.
- **Tones mode:** one beep per number (3, 2, 1, the last one higher), all before the microphone opens. One falling tone to stop, after it closes. The same tones are used when no voice is available. Tones are generated in code and played through `AudioTrack`, so there are no sound files and we know when they end. `ToneGenerator` and `MediaActionSound` are not used for this: they play in the background and report no end, so the sound could land in the video.
- **Voice not available:** use tones, never delay or block recording.
- **Volume at zero:** show "Your phone's sound is off". The big numbers and a vibration (before the start only) still guide the user.
- **Other sounds:** we hold exclusive audio focus while recording, which pauses music and discourages notification sounds. We cannot silence everything.
- **TalkBack** speech would be recorded, so the timer is not announced during recording, and tap sounds are off on this screen.
- **Finalize does not arrive in 10 s:** no "stopped" voice, show "Checking your video…", and keep waiting. The file may still be being written, so nothing is deleted, moved or uploaded and Record stays disabled while CameraX holds it. A late Finalize is accepted normally. Recovery (5.4) runs only when Finalize reports an error, or on the next process start.
- Where `mustPlayShutterSound()` is true (Android 13+), the system video sound plays before the microphone opens, followed by a fixed wait, and it cannot be turned off **[LIVE]**.

### 5.3 Limits

- **Space:** before recording, estimate minutes left at the chosen quality and show it when under 30. Set a file size limit that leaves 300 MB, so the phone never fills completely. A file stopped by this limit is valid **[V]**. Refuse to start unless 3 minutes at the chosen quality fit above that reserve, and never under 500 MB free. That is about 1.3 GB free for 4K. If a lower quality would fit, offer it: "Record in HD instead?"
- **Length:** YouTube allows 15 minutes unless the channel is verified. We read `longUploadsStatus` **[V]**. If it is not `allowed`, show a gentle note at 13:00 but **do not stop**. Losing the end of a school play is worse. The file waits as "Needs YouTube verification" with a link to youtube.com/verify and uploads afterwards. Splitting into parts can come later.
- **Quality and shape:** see 5.5.

### 5.4 Interruptions

| Event | Behaviour |
|---|---|
| Home, screen off, another app, incoming call screen | Stop and save. v1 does not record in the background: it is safer for privacy and simpler to understand. On return: "We saved your video when you left the app." |
| Phone rings as a small pop-up, not answered | Recording continues. A ringing call is not an active call, so we keep the microphone **[V][LIVE]**. The ringtone may be heard in the video unless calls are silenced (5.7). |
| Call answered from a small pop-up | Android gives the microphone to the call and we get silence **[V]**. Detect it, stop and save, no spoken prompt during the call. |
| Already in a call when starting | "Finish your call first, so your video has sound." |
| Screen timeout | Screen stays on while recording. |
| Rotation | Orientation is locked from countdown to stop. Large screens may ignore the lock, so STOP and the timer must also survive a resize **[LIVE]**. |
| Camera taken by another app, or overheating | CameraX finalizes with "source inactive" and the file is usable **[V]**. Save it and explain. |
| Battery at 5% | Stop and save while there is still power to write the file. Warn at 10%. |
| Storage full | Limit reached: save. "Insufficient storage": the file may or may not exist **[V]**, so inspect it. |
| Camera permission refused | Explain screen with a Settings button. |
| Microphone refused | Ask: "Record without sound?" Never record silently without saying so. |
| Permission removed while recording | Android kills the app. Recovery handles it. |
| Double tap on the button | Taps within 600 ms of a state change are ignored. The state machine also rejects them. |
| App crash, kill, dead battery | Next launch finds rows in `RECORDING` with no live session and inspects the file. Playable: "We rescued a video." Damaged: keep it for 30 days, offer retry and support. Empty: remove the row. |

### 5.5 Video quality and shape

Settings shows two choices, in plain words with the technical name beside them.

| Setting | Options | CameraX |
|---|---|---|
| Quality | HD (720p), Full HD (1080p, default), 4K (2160p) | `Quality.HD`, `FHD`, `UHD` **[V]** |
| Shape | Tall 9:16 (default), Classic 3:4 | `setAspectRatio(RATIO_16_9)` or `RATIO_4_3`, the only two values offered **[V]** |

CameraX names shapes for landscape. Holding the phone upright gives 9:16 or 3:4. Holding it sideways gives 16:9 or 4:3. The setting shows both, and the preview shows the exact frame that will be recorded.

**Detection, per camera (front and back differ):**
1. `Recorder.getVideoCapabilities(cameraInfo).getSupportedQualities(SDR)` gives the qualities that work with a preview **[V]**.
2. That list does not promise every shape. For each quality and shape, build the preview and `VideoCapture` we would really use and ask `CameraInfo.isSessionConfigSupported()` (CameraX 1.6+) **[V][LIVE]**. This is needed because CameraX fails to bind when no size matches both settings **[V]**.
3. Unsupported choices are **hidden**, not greyed out. If one choice is left, the row is plain text.
4. A new choice needs a new `Recorder`, so it applies only in Ready, never during a recording.

**If a saved choice is not available** (other camera, OS update, bind failure): keep the shape and step down 4K → Full HD → HD. If that fails, use CameraX's default selection. Show one line, "Recording in Full HD on this camera", and leave the saved setting alone. HDR stays off in v1.

**What 4K costs.** Planning figures, at 10 Mbps upload speed. The app computes its own from the real bitrate. **[LIVE]**

| Quality | Video bitrate | Per minute | 10 minutes | Upload time for 10 minutes |
|---|---|---|---|---|
| HD | about 10 Mbps | 75 MB | 0.8 GB | 10 min |
| Full HD | about 17 Mbps | 130 MB | 1.3 GB | 17 min |
| 4K | 45 Mbps (our cap) | 340 MB | 3.4 GB | 45 min |

- YouTube recommends 35 to 45 Mbps for 4K at 30 frames per second **[V]**. We request 45 with `setTargetVideoEncodingBitRate`, which is a target and not a guarantee **[V]**. HD and Full HD use CameraX's own bitrate.
- Choosing 4K shows once: "4K looks sharpest, but uses about 3 times the space and takes about 3 times longer to upload." With "Use mobile data" on, it also warns about data use.
- A background worker gets about 10 minutes at a time (7.5), so a long 4K video may need several turns. Chunks make this safe, only slower.
- With "delete after upload", the 24-hour wait (section 10) means a day of 4K stays on the phone. The gallery shows space used.
- 4K heats the phone. On a severe thermal warning during recording, show "Phone is getting hot". If the camera then stops, 5.4 saves the file. We do not change quality mid-recording.
- Files above 4 GB must be proven to finalize, recover after a crash, play and upload **[LIVE]**.

**Shorts.** YouTube treats a square or vertical video of up to 3 minutes as a Short **[V]**. Both shapes the owner asked for are vertical when the phone is upright, so most short clips will appear as Shorts. Visibility still applies. Settings and the first review card say: "Upright videos up to 3 minutes appear as Shorts on YouTube. Hold the phone sideways to avoid this." See O11.

### 5.6 Full screen while recording

- **Enter at Countdown**, not at Recording, so nothing moves at the moment recording begins. `WindowInsetsControllerCompat.hide(systemBars())` with `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`: an edge swipe shows the bars briefly over our content, then they hide again **[V]**. This also makes accidental exits harder.
- **On screen, always:** timer, "RECORDING" with the blinking dot, the red border, and STOP. They never fade or auto-hide. Gallery, settings and other controls are removed.
- **Placement:** STOP and the timer use the insets the bars *would* take (`systemBarsIgnoringVisibility`, display cutout, gesture area). So they do not jump, and a returning bar or a camera hole never covers them. STOP is at least 88 dp and the timer has a solid backing.
- **Preview** is fitted, not cropped, so the user sees the true frame. Controls use the empty bands where there are any.
- **Bars return** at Finalizing, Cancel, Failed and on every exit path. Visibility is derived from `RecordingState` in one place, never toggled by buttons. It is applied again when the window regains focus, because dialogs and pop-ups can bring the bars back.
- **Back** during recording asks "Stop recording?" (Stop / Keep recording) while recording continues. Home stops and saves (5.4).
- Split screen and desktop windows may keep a caption bar **[V]**. The layout must still show STOP and the timer in the smallest window.
- Android may show its own "Viewing full screen" hint the first time. The hidden bars are first used in the setup test recording, so the hint appears there **[LIVE]**.

### 5.7 Silencing calls while recording

**Goal:** a ringing phone does not disturb or end a recording. **Off by default**, offered in Settings and once after a call has interrupted a recording. It can hide an urgent call, so it must be a clear choice.

| Option | Verdict |
|---|---|
| **Do Not Disturb, "alarms only"** | **Chosen.** One user-granted access, no phone permissions. Blocks every caller, including favourites and repeat callers **[V]**. Also stops notification sounds. Alarms still sound. |
| DND "priority only" | Rejected. The user's exceptions could still ring in the middle of a recording. |
| DND "total silence" | Rejected. It mutes alarms too, and Android excludes call audio from it **[V]**. |
| Ringer to silent | Rejected. Changes a global setting we would have to restore, and the call pop-up remains. |
| End calls with `ANSWER_PHONE_CALLS` | Rejected. Hangs up on people, and needs a sensitive phone permission. |
| `CallScreeningService` | Rejected. Built for calls from numbers **not** in the user's contacts **[V]**, so family would still ring. It would also take the caller-ID role from another app. |
| Default phone app, airplane mode | Rejected. Far beyond our purpose, or not possible for us. |
| Audio focus only | Already held. Does not stop a ringtone. |

**Access.** Declare `ACCESS_NOTIFICATION_POLICY`. Explain first, then open `ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS`, and read `isNotificationPolicyAccessGranted()` on return **[V]**. Refused or removed later: the switch shows "Needs permission" and recording works as usual. Hide the option if the phone has no such screen.

**Mechanism by version**

| Android | How |
|---|---|
| 10 and newer | One rule of our own, "Recording a video": `AutomaticZenRule` with filter `INTERRUPTION_FILTER_ALARMS` and a configuration activity. Switched with `setAutomaticZenRuleState` **[V]**. On 15+ its type is `TYPE_IMMERSIVE` **[V]**. The rule is created once and reused. |
| 8 and 9 | `setInterruptionFilter(ALARMS)` after saving the current filter. Skip if it is unknown, or already as strict. |

**Android 15 and newer.** Apps targeting 15 cannot change the global DND state or turn DND off. `setInterruptionFilter` only switches an implicit rule of the app **[V]**. Android combines all rules and the most restrictive wins **[V]**. This suits us: we use our own rule on every version from 10, never the global calls. If the user edits or disables our rule (`areAutomaticZenRulesUserManaged`), we respect it and link to the system screen.

**Switching on and off**
```
countdown voice ends ─ save marker ─ set watchdog alarm ─ rule ON ─ recorder.start()
Finalize, failed start, or 10 s after Stop ─ rule OFF ─ cancel alarm ─ clear marker ─ "stopped" voice
```
- It is armed after the countdown and released before "Recording stopped", because DND mutes some audio streams **[V]** and could mute our own voice.
- Arming is limited to 500 ms. On failure we record anyway.
- The screen shows "Calls silenced" only when `getCurrentInterruptionFilter()` confirms it. It is never assumed.
- If the user turns DND off during a recording, Android ignores our further "on" requests for that cycle **[V]**. We do not fight it. The label disappears.

**Restoring, even after a crash**
- *Android 10+:* we never touch the user's own DND, so switching our rule off returns the phone to exactly what the user has, including changes made during the recording.
- *Android 8 and 9:* put the saved filter back only if the current one is still the one we set. If the user changed it, leave it.
- *Crash or kill:* the rule can outlive the process, so a silent phone is the real danger. Three nets:
  1. The marker (`recording_id`, `rule_id`, `armed_at`, `previous_filter`) is saved **before** switching on. Every process start calls `recoverIfStale()` before the recorder accepts commands. A marker without a live recording means: switch off, then clear. The marker is cleared only after success.
  2. A watchdog alarm (`setAndAllowWhileIdle`, 15 minutes, renewed while recording) wakes the app if the user never opens it again.
  3. Boot and app-update receivers do the same.
- *Worst case:* about 15 minutes of silence after a crash, a little more if the phone is idle. "Force stop" also cancels alarms, so then our rule may stay on until the app is opened or the user turns DND off. Whether Android drops the rule on force stop, reboot, uninstall or removed access is **[LIVE]**.

**If a call still comes through**

| Case | Result |
|---|---|
| Call rings silently, not answered | Recording continues. Afterwards: "Calls were silenced while you recorded. Check for missed calls." We cannot see who called or whether anyone did, so we do not claim a missed call. |
| User answers anyway | Android gives the microphone to the call and our recording would get silence **[V]**. The user chose the call, so we stop, save the video up to that point and release the rule. No spoken prompt. On return: "We saved your video when you answered the call." |
| The phone app covers the screen without being answered | Same as leaving the app: stop and save (5.4). Whether "alarms only" always prevents this must be tested per phone maker **[LIVE]**. |
| Internet calls (WhatsApp and others) | Their notification is suppressed too. Full-screen behaviour differs by app **[LIVE]**. |

An active call is detected with `AudioManager.getMode()` and "source silenced" in CameraX's audio status **[V]**, so `READ_PHONE_STATE` is not needed.

**Text on the switch:** "Silence calls while recording. Your phone will not ring for anyone, even in an emergency, until you stop. Alarms still work."

**Google Play.** We found no Play rule that names Do Not Disturb access. The general rules apply: it must serve a feature described in the store listing, be asked for in context, be the minimum needed, and leave the app usable if refused **[V]**. The design meets these. We request no Call Log, SMS or phone permission, so those restricted policies do not apply. Recheck the policy before submission.

## 6. Saving, review and consent

After Saved, a review card shows the thumbnail, title ("Video, 23 December, 3:15 PM", in the user's language), description (may be empty), visibility, Made for Kids and the YouTube notice.

- **Auto-upload on** (chosen in setup): the card has a 10-second countdown with "Wait" and "Upload now". Touching any field stops the countdown. The job is queued at save time with a 10-second `not_before`, so it still goes ahead if the user leaves the app.
  - "Wait" or a touch moves the job `QUEUED → DRAFT` with a compare-and-set. If the engine was first, the card shows "Uploading" with the fields locked, so an edit is never silently lost.
  - A held draft is saved. If the user leaves, the gallery shows "Not uploaded yet" with an Upload button. It never goes ahead by itself.
  - Videos recorded while signed out are never sent automatically after sign-in. We ask once: "Upload 3 earlier videos to <channel>?"
- **Auto-upload off:** nothing is sent until "Upload" is tapped.

Titles are limited to 100 characters, descriptions to 5000 bytes, and `<` `>` are rejected **[V]**. We validate as the user types. Metadata is fixed once the upload session opens. Later changes are made in YouTube, because editing would need a wider permission.

## 7. Upload

### 7.1 State machine (saved in Room)

```
DRAFT ◄► QUEUED ─► PREFLIGHT ─► UPLOADING ─► PROCESSING ─► CONFIRMED ─► (DELETE_DUE ─► LOCAL_DELETED)
            ▲           │            │             │
            └─ WAITING(reason, notBefore) ◄────────┤        RECONCILING (did it arrive or not?)
                                                   └► REJECTED / NEEDS_USER(reason) / CANCELLED
```

`WAITING` clears by itself: `NETWORK`, `WIFI`, `QUOTA`, `CHANNEL_DAILY_LIMIT`, `SERVER_RETRY`, `ACCOUNT_SIGNED_OUT`.
`NEEDS_USER` needs a person: `SIGN_IN`, `PERMISSION_MISSING`, `NO_CHANNEL`, `VERIFY_FOR_LONG_VIDEO`, `FIX_DETAILS`, `FILE_DAMAGED`, `SENT_ELSEWHERE` (handed to the YouTube app), `SENT_UNCONFIRMED`.

**The no-duplicate rule:** once `final_chunk_sent` is set, a job can never go back to `QUEUED` or open a new session by itself, for any reason: retry, sign-out, lost key, erased YouTube data. It goes to `RECONCILING` or asks the user. `final_chunk_sent` is saved **before** the last chunk is sent.

**Cancel** works until then. After it, we say "This video is already on YouTube. You can delete it there", because our permissions cannot delete it.

### 7.2 One upload, step by step

1. **Preflight.** Get a token for the job's account. Call `channels.list(mine=true)` and compare the channel with the job's binding. No match: stop, send nothing. Check length against `longUploadsStatus`. Check the file size is unchanged.
2. **Open a session** with explicit privacy, Made for Kids and `notifySubscribers=false`. Set the `Slug` header to `<recordingId>.mp4`, which may let us recognise the video later **[LIVE]**. Save the session address (encrypted) **before** sending data. Opening a session probably uses one of the 100 daily uploads **[LIVE]**, so an open session is always reused.
3. **Send 8 MiB chunks.** Chunks must be a multiple of 256 KB and all the same size except the last **[V]**, so the size is fixed per session. A fresh token is fetched when needed, because tokens last one hour **[V]**.
4. **After every interruption, ask YouTube** how much it has (`Content-Range: bytes */TOTAL`). Its answer is the truth. Our saved number is only for the progress bar.
5. **Finished:** save the video ID in the same transaction that moves to `PROCESSING`. If the final reply is lost, asking the session again returns the same result **[V]**, so no duplicate is made.
6. **Processing check:** `videos.list(part=status,processingDetails,snippet,contentDetails)` after 1, 2, 5, 15, 30 and 60 minutes, then every 6 hours. After 72 hours stop checking often, keep the file, and tell the user.

### 7.3 Expired session

Sessions expire after an unstated time and then return 404 **[V]**.
- **Final chunk was never sent:** open a new session and start from zero.
- **Final chunk was sent and the reply was lost:** go to `RECONCILING`. Read recent uploads and match on file name, exact size and length (`fileDetails` is visible to the owner) **[LIVE]**. One match: adopt it. No match: ask the user, "This may already be on YouTube. Upload again?" Never re-upload automatically here.

### 7.4 Errors

| Response | Action |
|---|---|
| No network, timeout | `WAITING(NETWORK)`, resume when back |
| 500, 502, 503, 504 | Exponential backoff with jitter, 5 s up to 1 h. Obey `Retry-After`. |
| 401 | Clear the cached token, get a new one, try once. Then `NEEDS_USER(SIGN_IN)`. |
| 401 `youtubeSignupRequired`, or no channel returned | `NEEDS_USER(NO_CHANNEL)` with a "Create your channel" link |
| 403 `quotaExceeded` | App-wide quota. `WAITING(QUOTA)` until after midnight Pacific, when quotas reset **[V]**, plus up to 3 h random delay. Offer the YouTube app (section 8). |
| 403 `rateLimitExceeded` | Backoff with jitter |
| 400 `uploadLimitExceeded` | The channel's own daily limit **[V]**. Wait 24 h. |
| 403 `forbidden` | Check scopes. If fine, uploads may be paused on the channel. Explain, no retry loop. |
| 400 title, description or metadata errors | `NEEDS_USER(FIX_DETAILS)`, open the card on that field |
| `failed` or `rejected` after upload | `REJECTED` with the reason in plain words. **Keep the local file.** |
| Anything unknown | Three tries, then stop, report to Sentry, offer support |

Every waiting or failed state shows a plain sentence, what happens next, and one button. "Your video is safe on this phone" appears on all of them.

### 7.5 Where the upload runs

One `UploadEngine` holds all the logic. Android hosts only start and stop it.

| Situation | Host |
|---|---|
| User taps Upload or Retry, Android 14+ | UIDT job. Must be scheduled while the app is visible, and Google says not to use it for automatic features **[V]**. |
| "Upload now" on the review card | Same as a tapped Upload |
| Tapped upload on Android 8 to 13, or auto-upload while the app is still visible | WorkManager long-running worker, `dataSync` foreground service, started while visible. On Android 15+ this type is limited to 6 hours in 24 **[V]**. |
| Auto-upload after the user left the app | Ordinary WorkManager job. Android 12+ throws `ForegroundServiceStartNotAllowedException` if we start a foreground service from the background **[V]**. We always catch it and continue as an ordinary job. |
| Retry in the background (quota reset, network back, reboot) | Ordinary WorkManager job. It may be stopped after about 10 minutes, which is fine because every chunk is a checkpoint. |

**Notification permission** (Android 13+) is asked at the first upload, with one sentence of explanation. If refused, uploads still run, and every waiting or sign-in message is also shown in the app.

The notification shows progress with our own **Pause** and **Cancel**. If the user stops the job in Android's Task Manager, the process dies with no callback **[V]**. On next open we show "Upload paused. Continue?" instead of silently restarting.

**Network:** Wi-Fi only by default, so nobody gets a surprise bill. "Use mobile data" is a setting and a button on each waiting video. **Battery:** wait below 15% unless charging or the user tapped Upload.

## 8. Quota plan

1. **Before launch:** submit OAuth verification, then YouTube's Audit and Quota Extension Form. More than 100 uploads a day requires passing the compliance audit **[V]**. The owner submits both.
2. **Until approved:** limited testing track only, with a soft cap of 3 uploads per device per day. Expect about 30 to 50 active users.
3. **When quota runs out:** videos wait safely, with an honest message and a **"Send with the YouTube app"** button. That shares the file to the YouTube app, which does not use our quota. Before opening it, our own job moves to `NEEDS_USER(SENT_ELSEWHERE)`, otherwise it would upload a second copy after the quota resets. On return we ask "Did it upload?": Yes closes the job, No puts it back in the queue. We cannot confirm that upload, so the local file is never auto-deleted.
4. **Remote switch:** a small static file on mecres.com can pause uploads or show a notice. It cannot change addresses, accounts or privacy. If it cannot be read, the app works normally.
5. Other calls (1 unit each) share 10,000 units a day **[V]**. We estimate about 10 per upload, so uploads run out first.

## 9. Accounts

**Connecting.** One Google screen: `AuthorizationClient` with the account picker, both YouTube scopes, plus `openid email` so we know which account was chosen (the response does not say **[V]**). Then `channels.list(mine=true)` gets the channel. Users can untick single permissions **[V]**, so we check what was granted. Without `readonly` we cannot confirm processing or check the channel, so we explain and ask again.

**Every token call names the account** with `setAccount(saved account)`. Without it Play services uses the app's default account, which may be a different one. If the account is gone from the phone: `NEEDS_USER(SIGN_IN)`.

**Binding.** `bindingKey = HMAC-SHA-256(device secret, googleSub + channelId)`. It is stored with each job when the recording is saved. It lets us recognise the same channel for 7 days after sign-out without keeping its identity. It is derived from Google data, so it is erased then too (YouTube's 7-day rule). After that, or if the device secret is lost, the video has no binding and the user must choose the account. It is never guessed. A recording made while signed out has no binding until the user picks an account at upload.

**Sign out or switch, in this order:**
1. If uploads are pending, ask: "2 videos have not finished. **Finish first** / **Keep them on this phone** / Cancel".
2. Set the account to `SIGNING_OUT`. The engine stops between chunks and we wait for it (up to 10 s, then the network call is cancelled).
3. In one transaction: jobs with `final_chunk_sent = false` become `WAITING(ACCOUNT_SIGNED_OUT)`. Jobs already fully sent become `NEEDS_USER(SENT_UNCONFIRMED)`. Session addresses are erased, and channel name, picture, email, video IDs and links are erased.
4. Revoke with `revokeAccess` and clear the token. If offline, save a "revoke pending" flag, retry when online, and show the link to Google's permission page. The email needed for the retry is kept encrypted for at most 7 days.
5. Local videos stay on the phone.

**Then:**
- *Same channel signs in again (within 7 days):* the binding matches. Unsent jobs return to the queue. Fully sent jobs go to `RECONCILING`, never to the queue, because uploading them again would make a duplicate.
- *Different channel signs in:* old jobs stay paused. Each shows "Recorded for another account". **Upload to this account instead** creates a new job after a confirmation that names the new channel. Nothing moves by itself.
- *Signed out while YouTube was still processing:* we can no longer confirm it, so the local file is kept and labelled "Sent, not confirmed".

**Access removed at Google:** the next token request needs the user. Jobs move to `NEEDS_USER(SIGN_IN)` and one notification is shown. If not restored, YouTube data and bindings are erased within 30 days.

## 10. Local deletion

`DeletionPolicy` gives a permit only when **all** of these are true:

1. The user chose deletion in setup or settings. There is no preselected answer, and no answer means Keep. The setting is copied onto the job, so changing it later never surprises anyone.
2. `uploadStatus == processed` and `processingStatus == succeeded`, with no failure or rejection reason.
3. The video belongs to the bound channel, and its length matches ours within 2 seconds.
4. 24 hours have passed since confirmation (proposed, O4).
5. A **fresh** check right before deleting gives the same answer. Offline, an error, or a video missing from the reply (the user may have removed it on YouTube) means no deletion.
6. The file is not being played, shared or exported. A share counts for 24 hours, because the other app may read the file after ours is closed.

Then: mark `DELETE_DUE`, delete the file, mark `LOCAL_DELETED`. A crash in between simply repeats the delete. The thumbnail, title and date remain, and playing opens YouTube.

Setup says plainly: **"We can't bring the original back from YouTube."** The API has no way to download it.

**30-day rule:** a weekly job refreshes video status and channel details, up to 50 videos per call **[V]**. Anything not refreshed by day 28 is erased, including the video link. The card then says "Open YouTube to find this video". Our own thumbnail, title and date are not YouTube data and stay.

## 11. Storage and the risk of losing videos

- `allowBackup=false`, plus `dataExtractionRules` that exclude everything in `cloud-backup`, `device-transfer` and `cross-platform-transfer`, plus `fullBackupContent` for Android 11 and older. All are needed: `allowBackup=false` alone does not stop device transfer on some phones, and a missing section means everything is included **[V]**.
- No storage permissions are requested and no MediaStore code exists. A build check fails on `MediaStore` or `DCIM`.

### 11.1 Uninstalling with videos not yet uploaded

**Confirmed: an app cannot detect its own uninstall or show a message then.** Android tells *other* apps that a package was removed, but "the package that is being removed does not receive this Intent" **[V]**. No callback, dialog text or delay is available. Uninstalling deletes videos that are not on YouTube.

The best real alternative is to warn earlier and make data loss harder:
1. **Keep-data option.** `hasFragileUserData=true` makes Android ask the user whether to keep the app's data **[V]**. The wording and the default are Android's, not ours. It does not name the videos. Android 10+ only, and phone makers may differ **[LIVE]**. If data is kept, reinstalling should find it: startup recovery lists the videos and says "Welcome back. 3 videos are waiting." The Keystore key may be gone, which section 16 already handles. Kept files take space and cannot be opened until the app is reinstalled.
2. **"Before you uninstall" screen** in Settings and Help. This is the one place where our own message can appear. It says "3 videos are only on this phone" with **Upload now**, **Save a copy** and **Continue to uninstall**, which opens Android's app page. It cannot catch an uninstall started from the home screen or Play.
3. A custom "Manage space" screen replaces "Clear data" and lists videos not yet uploaded **[LIVE]**.
4. **Pending-video reminders.** A gallery banner: "3 videos are only on this phone", and a notification after 3 days (at most weekly): "3 videos are not on YouTube yet. Removing the app would delete them." Buttons: Upload now, Remind me later. The count comes from Room at the moment it is shown, and the notification is withdrawn when it reaches zero. If notifications are refused, only the banner remains.
5. **Save a copy** uses the system file picker (USB, Drive, a folder). It warns that copies in some folders may be backed up by Google Photos.
6. The setup slides say it once, in plain words.

## 12. Gallery, player and sharing

- **Grid** from Room, paged. Each tile has a thumbnail, length, date and one status in words: "On this phone", "Uploading 40%", "On YouTube". Thumbnails (about 40 KB) are made once after saving.
- **Play:** local file if present, in our own player. Otherwise open YouTube, where the user's own private videos work. We do not embed a player, because private videos generally fail in embeds.
- **Share**, from the grid and the player, asks one simple question:
  - *Send the link* (once on YouTube). If private: "Only you can open this link", with help to change it in YouTube.
  - *Send the video file* (if still on the phone), through `FileProvider` with one-time read access.
- **Delete** says exactly what is removed: "This removes it from your phone. It stays on YouTube." If it was never uploaded: "This is the only copy." During an upload, cancel first, wait for the engine, then delete.

## 13. Data model (Room)

```
recording    id (UUID) PK, created_at, duration_ms, size_bytes, width, height, has_audio, quality, ratio,
             file_state (RECORDING|READY|DAMAGED|DELETE_DUE|DELETED), stop_reason, title, description,
             thumb_path, version
upload_job   id PK, recording_id FK, binding_key, state, reason, not_before, attempt,
             privacy, made_for_kids, delete_after_upload,          -- NOT NULL, copied when queued
             session_uri_enc, chunk_size, confirmed_offset, final_chunk_sent,
             video_id, returned_privacy, yt_refreshed_at, confirmed_at, trigger, version
             UNIQUE(recording_id) WHERE state is active            -- one live job per recording
account      single row: binding_key, sub_enc, email_enc, channel_id, channel_title, long_uploads,
             state (ACTIVE|SIGNING_OUT|REVOKE_PENDING), yt_refreshed_at
consent      id, kind (PRIVACY|AUTO_UPLOAD|YT_NOTICE), text_version, locale, accepted_at
```

- Room cannot declare a partial unique index in annotations, so it is created in a migration callback and covered by a test.
- State changes use `UPDATE … WHERE id=? AND state=? AND version=?`. Zero rows changed means someone else moved first, so read again.
- Migrations are tested from every released version. Destructive migration is forbidden, because rows point at people's only copies.
- If the database is corrupt, a rebuild scans the vault folder and lists every video as "On this phone". Files are never deleted because a row is missing.
- Settings (DataStore): visibility, auto-upload, delete-after-upload, voice or tones, language, quality, shape, silence calls, mobile data, analytics, onboarding step. A separate `call_silence` record holds the marker from 5.7.

## 14. Concurrency rules

1. **One owner per thing.** `RecordingController` owns the camera, `UploadEngine` owns sessions, `VideoVault` owns files, `AccountManager` owns tokens. Everyone else sends requests and observes state.
2. **Recording commands go through one queue**, handled one at a time. Stop from the button, a call, low battery and leaving the app can arrive together. The first wins and the rest do nothing.
3. **One upload at a time**, guarded by a mutex in the engine. All hosts run in one process, so a UIDT job and a worker starting together cannot both send. Process death releases the mutex, and Room says where to continue.
4. **An account lock** covers "check binding, then send this chunk". Sign-out takes the same lock, so no chunk can start after sign-out begins.
5. **Lock order** is always account, then job, then file. Every wait has a timeout. A timeout is reported and only that job is retried.
6. **File leases:** play, share, upload and export each hold a lease. Deletion waits for zero leases.
7. **Database first, then action, then result.** Every action is safe to repeat.
8. **Recording beats uploading.** Uploads pause while recording, to protect frame rate and storage speed.
9. **`CallSilencer` has one owner**, the recording queue. Arm and release carry the recording id, so a late release from an old recording cannot switch off a new one. Recovery finishes before the first command is accepted.
10. A watchdog flags an upload with no confirmed progress for 5 minutes, restarts that job once, then shows a retry button. No screen can stay stuck.

## 15. Onboarding, settings, language and support

**Onboarding** (one idea per screen, speaker button on each, position saved):
1. Privacy and terms: accept. 2. "Record with one big button." 3. "It goes to your YouTube." 4. "It stays out of Google Photos." 5. Camera and microphone. 6. Sign in, or "Later" (recording works without it). 7. Who can see your videos: Unlisted, "Anyone who has the link" (marked recommended) / Private, "Only you" / Public, "Everyone". YouTube's own words stay visible. 8. Are your videos made for children? 9. Upload automatically? With the YouTube notice. 10. Delete from this phone after upload? Yes / No, with the warning. 11. Try a 5-second test recording, never uploaded.

Nothing is preselected on 7 to 10, and Next is disabled until the user chooses. Sentry and PostHog are not started before screen 1 is accepted. Usage statistics stay off until the user says yes there.

**Settings:** account (switch, log out), visibility, auto-upload, delete after upload, voice or tones, video quality, video shape, silence calls while recording, mobile data, language, usage statistics, privacy and terms, Google permissions link, "Before you uninstall", Help & support.

**35 languages.** Per-app language with system fallback, plurals through ICU, dates and numbers from the locale. Right-to-left languages (Arabic, Urdu and any others on the final list) are mirrored, but the timer, progress and player controls keep their standard direction. Layout tests run every screen in every language at 320 to 448 dp and font scale up to 2.0. The YouTube notice, consent and deletion texts need a human check in each language. Voice packs are optional downloads, and text always works without them. On a first run with no pack and no phone voice, Listen shows large read-along text and "Voice will download when you are online".

**Help & support** follows `CUSTOMER_FEEDBACK_STANDARD.md`. Exact labels: **Contact Support** (creates the ticket) and **Send Feedback**. They open `mecres.com/support/<product>/` in a locked WebView: our host only, no file access, context injected as an object, allow-listed keys only. We send `role=adult` and no `uid`, `email` or `name`. The user types an email if they want a reply. Offline shows a message, retry and the support address.

Needed on the website: a product entry in `support-config.js`, the new `app` value in the allow-list in `support.js`, a feedback survey, page translations (Battery Doctor has 14 languages, this app needs 35), and a privacy page section.

**Sentry and PostHog.** PostHog is EU Cloud, project id 413958, host `https://eu.i.posthog.com` **[V]**. Sentry uses this product's own project and DSN, never another Mecres product's. Both values come from the build (section 16.1). Automatic start is turned off for both, so nothing is sent before consent. Typed events only, for example `recording_started`, `recording_saved(duration_bucket, stop_reason)`, `upload_finished(size_bucket, attempts)`, `upload_waiting(reason)`, `capture_option_changed(quality, ratio)`, `call_silence(result)`, `uninstall_help_opened(pending_bucket)`, `contact_support_clicked`, `send_feedback_clicked`. Never sent: titles, descriptions, file names, video or channel IDs, links, email, tokens, session addresses, screenshots, session replay. Usage statistics can be turned off again at any time, which also sends `an=0` to the support page. Whether that switch also stops crash reports is O8. Both SDKs' offline queues are tested, not assumed.

## 16. Security

**Threats**

| Threat | Protection |
|---|---|
| Video goes to the wrong channel | Binding, preflight check, account lock, `Mismatch` stops the job (sections 7, 9) |
| Video becomes public by mistake | Non-null privacy, explicit choice, returned value shown, "Everyone" needs a second confirmation |
| Token theft from the device | Tokens stay in memory only. Play services holds the grant. No refresh token stored. |
| Stolen session address used to interfere with an upload | AES-256-GCM with a Keystore key, erased when finished, never logged |
| Another app reads videos | Private storage. `FileProvider` exposes one file at a time, not exported. Nothing is exported except the launcher and the DND rule's settings screen, which ignores all input and shows no user data. Boot, update and alarm receivers are not exported. |
| Tampered WebView page | Host allow-list, HTTPS only, no JavaScript bridge that returns data, external links open in the browser |
| Fake build using our client ID | Android OAuth clients are tied to package and signing certificate. Turn on Google's app ownership verification. The client ID is public by design, and no secret is in the app. |
| Someone burns our shared quota | Per-device cap, quota alerts, remote pause. A modified client can ignore the cap, so this is only partly solved without a backend. |
| Bad voice pack | Size and SHA-256 are checked against a signed list before playing (voice plan, section 5) |
| Hostile text in titles | Length and character checks, JSON encoding, never put into HTML |
| Secret recording of other people | No background or hidden recording, visible state, Android's camera indicator |
| Phone left silent after a crash, so an urgent call is missed | Off by default, clear warning, marker, watchdog alarm, boot and start-up recovery (5.7) |
| Keys leaked through the public repo | Section 16.1 |
| Supply chain | Locked and verified dependencies, secret and dependency scans in CI, monthly review |
| Someone holding the unlocked phone | Optional app lock for the gallery (later) |

**Cryptography** (one small module, every stored value carries a version): AES-256-GCM with random nonces, HMAC-SHA-256 for bindings, `SecureRandom`. If the Keystore key is lost, the user signs in again and picks the account for waiting videos. Unsent jobs restart, fully sent ones follow the no-duplicate rule. No video depends on that key. TLS 1.3 comes from Google's servers and the phone's own library. We prefer the hybrid post-quantum exchange `X25519MLKEM768` where both sides offer it and will test what is really negotiated rather than claim it **[LIVE]**. No certificate pinning on Google hosts, because their certificates change without notice.

**Video files** rely on Android's file-based encryption and app isolation. Encrypting them again would add a key that, if lost, destroys the only copy, and would complicate crash recovery. Proposed: do not add it in v1.

**Zero-knowledge note**

| Data | Can Mecres read it? | Can it be zero-knowledge? |
|---|---|---|
| Videos, titles, YouTube identity | **No.** They never reach us. | Already true for Mecres. |
| Videos on YouTube | Google can. | **No.** YouTube must read a video to process and play it. |
| Support tickets and feedback | Yes, us and PostHog. | Possible with encryption to a support key, but it loses PostHog's inbox, search and email replies. Not proposed. We collect little instead. |
| Analytics and crash reports | Yes, content-free. | Not practical. Kept minimal, with opt-out. |

Tradeoffs: we cannot restore a lost video, see why one user's upload failed without their help, or manage quota fairly across users. Support will ask the user to read out a short error code. An encrypted backup on our servers could be zero-knowledge, but it brings storage cost, recovery keys, and permanent loss if the key is lost.

**Before release:** threat model review, Semgrep, gitleaks and dependency scan, manual review of auth, account and deletion code, entry in the security review log, Play Data safety form.

### 16.1 Keys in a public repository

`github.com/developer-mecres/mecres-camcorder` is **public**. Everything committed, including history, must be treated as published.

| Value | Local build | CI | Secret? |
|---|---|---|---|
| `SENTRY_DSN` | `local.properties` (untracked) | GitHub Actions secret | Sentry says a DSN is safe to be public: it only allows sending events **[V]**. Anyone holding it can send junk, so we still keep it out. |
| `POSTHOG_PROJECT_TOKEN` (`phc_`) | `local.properties` | Secret | Same handling. It also ends up inside the app. |
| PostHog host, project id | Committed | Committed | No |
| Sentry upload token, PostHog personal keys, Play service account | Never on the app path | Secret, release job only | **Yes.** Never in the app or `BuildConfig`. |
| Signing keystore and passwords | Outside the repo | Secret, protected release environment | **Yes** |

- **How it works:** Gradle reads the environment first, then `local.properties`, and writes `BuildConfig` in `:platform:telemetry` only. A committed `local.properties.example` lists names with empty values.
- **Missing value:** debug and fork builds run with telemetry off and no error. A **release** build fails, so we never ship blind.
- **Honest limit:** the DSN and project token can be extracted from any published APK. Keeping them out of Git stops scrapers and copied forks, not a determined person. Use rate limits and spike alerts, and rotate if abused.
- **Forks:** GitHub does not pass secrets to workflows triggered from forks **[V]**. Do not use `pull_request_target` to run fork code.
- **Guards:** `.gitignore` covers `local.properties`, keystores and `google-services.json`. Gitleaks runs before each commit and in CI, with added rules for `phc_`, `phx_` and Sentry DSNs. GitHub push protection is on. CI never prints values.
- **If one is committed:** rotate it first, then clean the history. Deleting the line is not enough.
- The same applies to this document, issues, screenshots and the clickable mockup hosted in the repo: no DSN, no token.

## 17. Is a backend needed?

**Not for v1.** Uploading, tokens and status all work from the phone.

A backend would help with sharing quota fairly, and with Play Integrity abuse checks. It should come only if quota stays scarce after the audit. It would hand out upload permits and hold no tokens, videos or titles. Routing videos through us is rejected: high cost, high risk, and it would end the zero-knowledge position.

## 18. Verification

### 18.1 Walk-throughs

| # | Scenario | Trace | Result |
|---|---|---|---|
| W1 | Normal, auto-upload and delete on | Ready → countdown → Recording → Saved → 10 s → PREFLIGHT ok → UPLOADING → PROCESSING → CONFIRMED → 24 h → re-check ok → deleted | One video, right privacy, file removed last |
| W2 | Phone dies while recording | Row is `RECORDING` → next launch inspects the file → playable → READY | "We rescued a video" |
| W3 | App killed at 60% | Room has the session → host restarts → ask YouTube → continue from its number | No restart, no duplicate |
| W4 | Last reply lost | `final_chunk_sent` → ask session → original result → PROCESSING | No duplicate |
| W5 | W4, but session expired | RECONCILING → match found: adopt. None: ask the user. | No silent duplicate |
| W6 | A has 2 pending, user switches to B | Lock → engine stops → jobs paused and purged → B connects → bindings differ → stay paused | Nothing reaches B unless confirmed |
| W7 | A's Google account has two channels and the other one is picked | Channel differs → binding differs → treated as W6 | Correct channel only |
| W8 | Quota used up | 403 → wait until after midnight PT plus random delay → background retry. YouTube app offered. | Video safe, user informed |
| W9 | Processing fails | `failed` → REJECTED → no permit | File kept |
| W10 | Offline for a week, then online | WAITING → network → preflight → upload | Works, only expired tokens refreshed |
| W11 | Delete tapped while uploading | Cancel → engine stops → leases zero → delete with user permit | No crash, no half state |
| W12 | Stop tapped as a call arrives | Two stops queued → first wins | One file, one saved event |
| W13 | Uploads fine, but the channel forces private | Returned privacy differs → shown: "YouTube set this to Only me" | No false promise |
| W14 | Offline sign-out | Local purge at once, `REVOKE_PENDING` → revoke when online | Access ends, user told |
| W15 | A signs out while the video is processing, then A returns | `SENT_UNCONFIRMED` → RECONCILING → adopt, or ask | No duplicate |
| W16 | Quota out, user sends with the YouTube app, quota resets | Job is `SENT_ELSEWHERE`, so the retry skips it | No duplicate |
| W17 | Auto-upload, user leaves after 3 s on Android 12+ | Ordinary job → chunks → stopped at about 10 min → continues later | Slower, but arrives |
| W18 | Cancel tapped during the countdown voice | `Cancelled` → Ready | Never records after Cancel |
| W19 | Phone rings, silence on, not answered | Rule on → no sound → Recording continues → Stop → rule off → "stopped" voice | One full video, DND as the user had it |
| W20 | App killed while recording with silence on, never reopened | Marker saved → alarm within about 15 min → no live recording → rule off | Phone rings again, video rescued on next open |
| W21 | User had DND on, or changes it while recording (Android 10+) | Only our rule changes | User's own choice stays |
| W22 | User answers the call | Mode becomes in-call → stop → Finalize → rule off → no voice | Video saved up to the call |
| W23 | 4K saved, user switches to a front camera without 4K | Not offered → step down, same shape → one-line note | Records in Full HD, setting kept |
| W24 | Uninstall with 2 pending, data kept, reinstall | Startup recovery → rows and files found | "Welcome back", nothing lost |

### 18.2 Tests

- **Unit (`:domain`):** every state and event pair for both machines, including illegal ones. `DeletionPolicy` as a full truth table. Backoff with a fake clock. Quota reset across daylight saving.
- **Property tests:** random mixes of crash, network loss, sign-out, switch and retry against a fake YouTube. Always true: never sent to an unbound channel, never deleted without a permit, never two videos from one recording without the user's confirmation.
- **Fake YouTube server** (MockWebServer): 308 with and without `Range`, lost final reply, 404, every error in 7.4, slow and cut connections.
- **Race tests** with controlled coroutines, no sleeps: sign-out against chunk, delete against play, double start, two hosts at once.
- **Room:** migrations, corrupt database rebuild, process death between every pair of steps.
- **Audio:** record with loud prompts on several phones, on speaker and Bluetooth, and check that the prompt is absent from the track.
- **Real devices:** low-end Android 8, Samsung, Pixel, Xiaomi, latest Android. Calls, storage full, battery pull, uninstall and keep data. Confirm Google Photos shows nothing.
- **Calls and DND:** on Android 8, 9, 10, 14, 15 and latest: ring, answer, reject and internet call, with silence on and off. Kill, force stop, reboot, update and uninstall while armed. Access removed while armed. After each: is the phone's DND what the user had?
- **Capture options:** every offered quality and shape binds and records on every test phone, front and back. Nothing unsupported is shown. 4K for 20 minutes: heat, size, over 4 GB.
- **Full screen:** STOP and timer visible with cutouts, 3-button and gesture navigation, swiped-in bars, split screen, font 2.0.
- **Repo:** gitleaks over full history is clean. A clean clone without keys builds and runs. A release build without keys fails.
- **UI:** layout matrix, right-to-left, TalkBack, font 2.0, animations off, and 5 seniors or non-technical users: "Is it recording right now?"
- **Real API** in a test project, few runs because of quota. The release build is tested, not just debug.

### 18.3 Prove first (spikes, before feature work)

1. Kill the app while recording: is the file playable? 2. Does `fileDetails` show our file name and size, and how soon? 3. When exactly is quota charged? 4. Does the token call work in the background, and does the channel stay the same for accounts with several channels? 5. Bluetooth routing and guard gap. 6. Keep-data, reinstall and manage-space on Samsung and Xiaomi. 7. Does "alarms only" keep the call screen away on Pixel, Samsung and Xiaomi, and does our rule survive kill, force stop and reboot? 8. Does `isSessionConfigSupported` match real binding for every quality and shape? 9. 4K files over 4 GB: finalize, crash recovery, upload.

## 19. Build order, open decisions, sources

**Order:** spikes → domain and store → recording → gallery → account → upload → deletion → onboarding, languages and voice → support and telemetry → security review → limited test → audit → launch. Start OAuth verification and the quota form as soon as the privacy page and a working build exist, since they take the longest.

**Decisions for the owner**

| # | Question | Proposed |
|---|---|---|
| O1 | Who submits OAuth verification and the quota audit, and do we hold public launch until quota is raised? | You submit. Hold the launch. |
| O2 | Auto-upload: on after a clear yes in setup with a 10-second wait, or a tap each time? | On after a clear yes. If Google's audit objects, switch to a tap. |
| O3 | Leaving the app while recording: stop and save, or keep recording with a notification? | Stop and save |
| O4 | Wait 24 hours before deleting the local copy? | Yes |
| O5 | Recommended visibility | Unlisted ("Only people with the link") |
| O6 | Videos over 15 minutes on unverified channels: keep and wait, or split into parts? | Keep and wait. Splitting later. |
| O7 | Only one signed-in account at a time? | Yes for v1 |
| O8 | Does "usage statistics off" also stop crash reports? | Yes, simplest promise |
| O9 | Share `:designsystem` as a library or copy it? | Copy for v1, share later |
| O10 | **Name decided 2026-12-23: Mecres Camcorder**; package `com.mecres.camcorder` **locked by the owner 2026-12-23**. | No "YouTube", "YT" or variant in the name: the brand rules forbid it **[V]**. "Works with YouTube" in the description is fine. |
| O11 | Upright clips up to 3 minutes become YouTube Shorts. Accept, or suggest holding the phone sideways? | Accept 9:16 as the default and explain it once |
| O12 | "Silence calls while recording": off by default, with the emergency warning? | Yes, off |
| O13 | User answers a call while recording: stop and save, or go on filming without sound? | Stop and save |

**Sources (official):**
[videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert) · [videos resource](https://developers.google.com/youtube/v3/docs/videos) · [videos.list](https://developers.google.com/youtube/v3/docs/videos/list) · [channels](https://developers.google.com/youtube/v3/docs/channels) · [errors](https://developers.google.com/youtube/v3/docs/errors) · [resumable upload](https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol) · [quota costs](https://developers.google.com/youtube/v3/determine_quota_cost) · [quota and audits](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits) · [revision history](https://developers.google.com/youtube/v3/revision_history) · [API Terms](https://developers.google.com/youtube/terms/api-services-terms-of-service) · [Developer Policies](https://developers.google.com/youtube/terms/developer-policies) · [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality) · [scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification) · [Android authorization](https://developer.android.com/identity/authorization) · [UIDT jobs](https://developer.android.com/develop/background-work/background-tasks/uidt) · [service timeouts](https://developer.android.com/develop/background-work/services/fgs/timeout) · [Auto Backup](https://developer.android.com/identity/data/autobackup) · [CameraX releases](https://developer.android.com/jetpack/androidx/releases/camera) · [recording errors](https://developer.android.com/reference/androidx/camera/video/VideoRecordEvent.Finalize) · [sharing audio input](https://developer.android.com/media/platform/sharing-audio-input) · [application manifest](https://developer.android.com/guide/topics/manifest/application-element) · [Intent, package removed](https://developer.android.com/reference/android/content/Intent#ACTION_PACKAGE_REMOVED) · [CameraX video](https://developer.android.com/media/camera/camerax/video-capture) · [Recorder.Builder](https://developer.android.com/reference/androidx/camera/video/Recorder.Builder) · [CameraInfo](https://developer.android.com/reference/androidx/camera/core/CameraInfo) · [immersive mode](https://developer.android.com/develop/ui/views/layout/immersive) · [Android 15 changes](https://developer.android.com/about/versions/15/behavior-changes-15) · [NotificationManager](https://developer.android.com/reference/android/app/NotificationManager) · [AutomaticZenRule](https://developer.android.com/reference/android/app/AutomaticZenRule) · [call screening](https://developer.android.com/develop/connectivity/telecom/dialer-app/screen-calls) · [Play permissions policy](https://support.google.com/googleplay/android-developer/answer/16558241) · [YouTube bitrates](https://support.google.com/youtube/answer/1722171) · [Shorts](https://support.google.com/youtube/answer/15424877) · [Sentry DSN](https://docs.sentry.io/concepts/key-terms/dsn-explainer/) · [PostHog Android](https://posthog.com/docs/libraries/android) · [GitHub secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

The 15-minute rule comes from the `longUploadsStatus` docs. "Private videos generally do not play in embeds" and "originals cannot be downloaded through the API" come from the brief and were not re-checked.

## Owner requirements added 2026-12-23 (recorded only; not yet designed)

**Do not start implementation until the owner says so explicitly.** When implementing the items below: Opus designs (edge cases, offline resilience, race conditions, efficiency, coding standards), Sonnet implements.

1. Ensure the user has a YouTube channel (guide creation if not) and is phone-verified (guide verification; `channels.list` `status.longUploadsStatus` indicates long-upload eligibility).
2. Onboarding offers to upload existing DCIM videos.
3. Gallery shows local videos (app recordings and DCIM/gallery folders) and Google Photos, as two choices.
4. If Google storage is full: help the user move large Google Photos videos to YouTube (download if space allows, upload, warn it takes time and not to uninstall or delete meanwhile), then offer deletion only after publish is confirmed.

Limits checked against official docs on 2026-12-23:
- Google Photos cannot be listed, sorted by size or deleted from by third-party apps. Only videos the user picks in the Photos Picker can be fetched; no file size is returned; the download is a high-quality transcode, not the original. So "top 10 largest" is user-picked, and deletion is done by the user in Google Photos.
- Drive `about.get` (`drive.file` / `drive.appdata`) gives total Google storage use, not the Photos share.
- `READ_MEDIA_VIDEO` for DCIM needs a Play declaration (gallery-type core use) and a system-picker fallback.
- Bulk uploading existing videos draws on the shared 100 uploads/day quota.

## Owner decisions from demo review, 2026-12-23 (recorded only)
- Primary action always visible without scrolling on every screen.
- Settings: Compact / Comfortable (default Comfortable); theme Light / Dark / System (default System).
- YouTube sign-in is mandatory. No channel: take the user through creating one (no API creates it; open YouTube and re-check on return).
- Onboarding ends with an "experimental app" notice. Telling users when uploads stop working needs a remote notice mechanism (no backend in v1: to design). If upload permission stops working, tell the user and offer saving to DCIM (Google Photos may then back it up).
- Google Photos transfer shows "Downloading from Google Photos", then "Uploading to YouTube", and asks the user to keep the app open.
- No delete from Google Photos (not permitted by Google's API); only open Google Photos.

## Owner requirements added 2026-12-23: videos downloaded from Google Photos (recorded only; not yet designed)

- The user downloads from Google Photos themselves (MP4, or a ZIP for several). The app tells them this, helps them pick the files from Download, unpacks ZIPs, shows the videos in My videos and uploads them to YouTube.
- When the upload starts, ask: "Do you want to delete these downloaded videos once their upload is successful?" Delete only after confirmed success; a ZIP only after every video in it succeeded. This never deletes from Google Photos.
- Picker route: file sizes are unknown before download. Show video count and free space; check space before each download.
- To design: Android 11+ scoped storage (ZIPs need the system file picker; no all-files access), system delete confirmation, ZIP safety (path traversal, size/entry limits, free-space check, resume, partial files), duplicates.

## Owner requirements added 2026-12-24 (recorded only; mockups first, then implement on explicit go-ahead)

- Usage and crash reports: EEA/UK (and unknown region) = switch in setup step 5, off until turned on; elsewhere = switch in Settings only, on by default.
- After an upload that auto-deletes the local video, say how much phone space was freed.
- After the first successful upload: ease survey (very easy / easy / difficult / very difficult). PostHog survey.
- After the third: happy/angry. Happy: offer Play Store rating. Angry: feedback form (standard categories + text). PostHog surveys.
- Open risk: Google's in-app review guidance forbids asking opinion before a rating button or card.
- PostHog surveys are headless (type api) and use the public project token: no relay or secret needed (see Mecres-Support-Relay/docs/FEEDBACK.md). Support tickets: reuse the relay by adding `camcorder` to APPS in src/validate.js; tickets go to project 410479, so no new secret. Camcorder's own project is 413958.

### YouTube upload rules checked 2026-12-24
- Permitted with user authorization (developer policies III.D.2). Express consent before every upload action, including automatic ones (III.E.3.4, III.I.2).
- User must be able to set title, description and public/private/unlisted (required minimum functionality).
- Link YouTube ToS, publish a privacy policy, one API project per app, default 100 uploads/day per project (audit needed for more).

## Owner decision 2026-12-24: review flow (replaces "Happy: offer Play Store rating")

- Happy: offer a Capterra review and remember the answer. A week or more later, right after an upload completes, request Google's in-app rating with no question or button before it.
- Open risks: Capterra's review guidelines forbid targeting users by expected sentiment, and its listings are aimed at business software. Play: asking only happy users is widely read as review gating, although the in-app review page only forbids questions before or during the rating card.
