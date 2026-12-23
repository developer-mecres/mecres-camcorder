# Architecture: Mecres Camcorder for Android (`com.mecres.camcorder`)

Mecres LLC. Current design, 2026-12-24. This replaces every earlier version and all appended notes. The approved demo (`design/prototype/index.html`) is the source of truth for screens. Where this design needs the demo to change, section 17 lists it.

**What it does:** press one big button, record a video, and the app puts it on the user's own YouTube channel. The recording never enters the phone's gallery, so Google Photos does not back it up.

**Who it is for:** adults, especially parents, seniors and people who are not comfortable with technology.

**Marks:** **[V]** checked in official docs (sources in [VERIFICATION.md](VERIFICATION.md)). **[LIVE]** must be proven on a real phone or the real API before we build on it. **[U]** believed but not verified. "Verify live, never trust docs" applies to all three.

| File | Contents |
|---|---|
| This file | Decisions, modules, interfaces, upload, accounts, deletion, data, setup, telemetry |
| [RECORDING.md](RECORDING.md) | Camera states, sound, limits, interruptions, quality, full screen, call silencing |
| [RELIABILITY.md](RELIABILITY.md) | Concurrency, stalls, process death, battery, offline, number safety, efficiency, failure reports |
| [SECURITY.md](SECURITY.md) | Two-part threat model, cryptography, keys in a public repo, ZIP and file safety |
| [PHASES-2-TO-4.md](PHASES-2-TO-4.md) | Imports, ZIP, Google Photos, surveys, ratings, languages, voice |
| [VERIFICATION.md](VERIFICATION.md) | Walk-throughs, tests, spikes, unverified claims, sources |
| [PHASE-1-WORK-BREAKDOWN.md](PHASE-1-WORK-BREAKDOWN.md) | Units, contracts, acceptance tests, who writes what |
| [LOCALIZATION-AND-VOICE.md](LOCALIZATION-AND-VOICE.md) | Phase 4 detail |

## 1. Decisions

### 1.1 Phases (owner, 2026-12-24)

| Phase | Contents |
|---|---|
| **1** | Record, upload, gallery, setup, help and feedback. English only. |
| **2** | Phone videos, Google Photos Picker, downloaded MP4 and ZIP import |
| **3** | Ease survey, happy/angry, ratings, "space freed" message |
| **4** | 35 languages and recorded voices |

Features of a later phase are **absent**, not greyed out. A build constant `PhaseFlags` decides, and setup counts only the steps that exist. Phase 1 therefore shows 7 steps, not 9: `introgp` waits for phase 2, and `existing` shows only the 5-second test (section 15). `introsave` also waits for phase 2, because it promises to upload earlier videos.

### 1.2 Owner decisions (approved 2026-12-24)

| # | Decision |
|---|---|
| O1 | The owner submits Google verification and the quota audit. Public launch is held until quota is raised. |
| O2 | Auto-upload is on only after a clear yes in setup. |
| O3, O13 | Leaving the app or answering a call while recording: stop and save. |
| O4 | The phone copy is deleted only 24 hours after a successful upload. The "space freed" message appears at deletion, not at upload. |
| O5 | Unlisted is suggested. Nothing is preselected. |
| O6 | Videos over 15 minutes wait until the channel is verified. |
| O7 | One account at a time. |
| O8 | One switch controls usage statistics **and** crash reports. Its starting position depends on region (section 15.3). |
| O9 | `:designsystem` is copied for v1. |
| O11 | 9:16 is the default, with one explanation about Shorts. |
| O12 | Silencing calls is off by default, with the emergency warning. |
| O14 | YouTube sign-in and a channel are mandatory before first use. |
| O15 | Feedback sends app version, OS version and locale. |
| O16 | Sonnet writes most code. Offline Qwen drafts only small pure-logic units. |

### 1.3 Technical decisions

| # | Decision | Why |
|---|---|---|
| D1 | The app talks straight to YouTube. No Mecres backend. | Videos and tokens never reach us. |
| D2 | Recordings live in `noBackupFilesDir/recordings/`. | App-private, invisible to MediaStore, always excluded from backup and device transfer **[V]**. |
| D3 | A database row is written before the camera starts, and every step is a saved state. | The app can be killed at any moment and recover. |
| D4 | Every upload job is tied to one channel, checked again before any byte is sent. | A video can never go to the wrong account. |
| D5 | Deletion needs "processed" from YouTube twice, at least 24 hours apart by **Google's clock**. | "Upload accepted" is not proof, and a wrong phone clock must not cost a video. |
| D6 | Sounds finish before the microphone opens, and "stopped" plays after it closes. | Prompts cannot be in the recording. |
| D7 | Scopes: `youtube.upload`, `youtube.readonly`, `openid`, `email`. | Upload alone cannot read processing status **[V]**. Nothing we ask for can edit or delete a video. |
| D8 | Adults only, not child-directed. | YouTube allows no uploads from child-directed clients **[V]**. |
| D9 | Uninstall is warned about beforehand, never promised at the time. | Android runs none of our code when the app is removed **[V]**. |
| D10 | Call silencing uses our own Do Not Disturb rule. | The user's own settings are never changed on Android 10+. |
| D11 | No key, token or DSN is committed. The repo is public. | Build-time values only (SECURITY.md section 5). |
| D12 | `compileSdk` and `targetSdk` 36, `minSdk` 26. | Play requires 36 for new apps **[V]**. Older phones are common in this audience. |
| D13 | No lock is ever held during a network call, a file copy or a wait for the user. | Removes the main cause of deadlocks (RELIABILITY.md section 1). |
| D14 | Tapped uploads use UIDT jobs on Android 14+. Automatic uploads there use ordinary WorkManager jobs. A `dataSync` foreground service runs only on Android 8 to 13. | Matches Google's rules, and the Android 15 six-hour limit never applies to us (section 7.5). |
| D15 | Help and feedback are native screens copied from `:designsystem`, not a WebView. | Same as our newest shared code, smaller attack surface, works offline for drafts. |

**The biggest launch risk is quota:** 100 uploads a day by default for the whole app, all users together **[V]**. Two videos each means 50 active users (section 8).

## 2. Google rules that shape the product

| Rule | Effect |
|---|---|
| Any screen where users click "upload" shows a set notice linking to the YouTube Terms and Community Guidelines **[V]** | Shown on the choices step, review card, and every Upload or Retry. Exact text (API Terms 9.1): "By clicking 'upload,' you certify that the content you are uploading complies with the YouTube Terms of Service (including the YouTube Community Guidelines) at http://m.youtube.com/terms. Please be sure not to violate others' copyright or privacy rights." A legal string: its meaning may not change. The button says "Upload". |
| Uploading for a user is allowed with their authorisation. Automatic uploads need prior, specific, express consent **[V]** | Auto-upload is a separate question. We store what was agreed, the text version and the time. |
| Users must be able to set title, description and privacy **[V]** | All three on the review card. **The demo has no description field yet** (section 17). |
| Users must be able to mark a video Made for Kids **[V]** | Asked once in setup, shown and changeable on every review card. The text explains that it means the audience, not who is in the video. |
| Missing `privacyStatus` means public **[V]** | Non-null in our code. A request without it cannot be built. |
| Unverified projects may upload public and unlisted videos within the default quota **[V]** | The channel may still force private, so we show the privacy YouTube returns. |
| `notifySubscribers` defaults to true **[V]** | We send `false`. |
| `hasPaidProductPlacement` has no default since 2026-11-16 **[V]** | Left unset. |
| Data we got from YouTube is refreshed or deleted within 30 days, and deleted within 7 days when the user asks **[V]** | Refresh job and sign-out purge (sections 9, 10). |
| One API project per client **[V]** | Never split users to get more quota. |
| Privacy policy accepted before use and always reachable, with links to Google's policy and Google's permissions page **[V]** | Setup privacy step, and Settings. |
| OAuth verification is required for launch. In **testing mode: at most 100 named testers, and each sign-in expires after 7 days [V]** | Testers sign in again every week. The app treats this as "Sign in again", loses nothing, and still records. |

## 3. Modules

Kotlin, Compose, coroutines. One Gradle build with one-way dependencies: `app` → `feature` → `domain` ← `data` and `platform`. Features never depend on each other. A build check enforces the table.

| Module | Responsibility | Depends on | Phase |
|---|---|---|---|
| `:app` | Navigation, object graph, startup recovery, manifest, build values | all | 1 |
| `:domain` | Pure Kotlin: value types, state machines, policies, interfaces. No Android imports. | none | 1 |
| `:core:reliability` | Stall monitor, supervised scopes, restart budgets, failure counters | domain | 1 |
| `:data:store` | Room, DataStore, video vault, encrypted fields | domain, reliability | 1 |
| `:data:youtube` | Sign-in, YouTube REST client, resumable protocol, error mapping | domain, reliability | 1 |
| `:platform:capture` | CameraX, quality detection, storage, call and battery monitors | domain, reliability | 1 |
| `:platform:silence` | Do Not Disturb rule, marker, watchdog | domain | 1 |
| `:platform:transfer` | Upload engine, its Android hosts, maintenance jobs, notifications | domain, reliability | 1 |
| `:platform:voice` | `VoicePrompts`, tone generator | domain | 1, 4 |
| `:platform:export` | Save a copy to the phone or a chosen place. **The only module allowed to use MediaStore.** | domain | 1 |
| `:platform:telemetry` | Sentry and PostHog behind one interface, scrubbing, switch, caps | domain | 1 |
| `:designsystem` | Copied theme, components, layout tests, and `support/` (tickets, feedback) | none | 1 |
| `:feature:setup` | Setup steps, consent, sign-in, channel and verification guides | domain, designsystem | 1 |
| `:feature:record` | Home, camera, countdown, review card | domain, designsystem | 1 |
| `:feature:gallery` | Lists, player, share, delete | domain, designsystem | 1 |
| `:feature:settings` | Settings, uninstall help, Help & support | domain, designsystem | 1 |
| `:platform:imports`, `:feature:imports` | Pickers, copy, unzip, Google Photos | domain, reliability | 2 |
| `:feature:feedbackprompts` | Survey rules and dialogs | domain, designsystem | 3 |

**Size rules:** one responsibility per file, under 300 lines, functions under 60 lines, enforced by curated detekt and ktlint. Every file starts with a purpose and rules comment, as in `:designsystem`. Every module has a one-page `README.md`: purpose, owner of what state, threading, failure behaviour.

**Copying `:designsystem`:** record the WhiteBear commit it came from. Raise its `compileSdk` to 36. **Remove the survey token and ids from `FeedbackSurveyClient.kt`** and pass them in from the build, because this repo is public. Camcorder uses its own brand colours through `DsBrand`.

| Choice | Reason |
|---|---|
| CameraX 1.7.0 **[V]** | Wide device support. Media3 muxer since 1.6, which should keep data after a crash **[LIVE]**. |
| Room (KSP) | We need transactions and compare-and-set. Settings use DataStore. |
| WorkManager plus `JobScheduler` | UIDT has no Jetpack wrapper **[V]**. |
| OkHttp, hand-written REST client | Four endpoints, and we must control the resumable protocol. |
| Media3 ExoPlayer | Local playback |
| AuthorizationClient (Play services) | Google's recommended way. We store no refresh token **[V]**. |
| Hand-written object graph | About 30 objects. No annotation processor, easy to read and test. |
| kotlinx.serialization | Strict parsing with typed models |

## 4. Key interfaces (`:domain`)

```kotlin
@JvmInline value class ByteCount(val value: Long)      // never Int, never negative
@JvmInline value class DurationMs(val value: Long)
@JvmInline value class WallMs(val value: Long)          // may jump: display and rough scheduling only
@JvmInline value class ServerMs(val value: Long)        // from Google's Date header: used for deletion
@JvmInline value class ElapsedMs(val value: Long)       // elapsedRealtime: timeouts and intervals

interface RecordingController {
    val state: StateFlow<RecordingState>
    fun start(request: RecordRequest)     // ignored unless Ready
    fun stop(reason: StopReason)          // safe to call many times, from any thread, never dropped
    fun cancelCountdown()
}
interface CaptureCapabilities { suspend fun options(lens: Lens): List<CaptureOption> }  // only what can really bind
interface CallSilencer {                  // failure never blocks recording
    val status: StateFlow<SilenceStatus>  // Off, NeedsAccess, RuleDisabled, Idle, Active, Failed
    suspend fun arm(id: VideoLocalId): ArmResult  // within 500 ms
    suspend fun release(id: VideoLocalId)
    suspend fun recoverIfStale()
}
interface VideoVault {                    // the only code that touches our video files
    suspend fun allocate(id: VideoLocalId): VaultFile
    suspend fun inspect(id: VideoLocalId): FileHealth       // Playable, Damaged, Empty, Missing, Unknown
    suspend fun lease(id: VideoLocalId, use: LeaseUse): Lease?   // null while a delete is running
    suspend fun delete(id: VideoLocalId, permit: DeletePermit): DeleteResult  // reports bytes really freed
    fun freeBytes(): ByteCount?
}
interface AccountManager {
    val active: StateFlow<AccountState>   // None, Active, NeedsSignIn, NoChannel, SigningOut
    suspend fun connect(host: AuthHost): ConnectResult // Connected, NoChannel, ScopeDenied, Cancelled, Offline, NotSupported
    suspend fun recheckChannel(): ConnectResult        // after "Create my channel" or "Verify"
    suspend fun signOut(): SignOutResult
    suspend fun token(expected: AccountBinding): TokenResult  // Token, NeedsUser, Offline, Mismatch
}
interface YouTubeGateway {
    suspend fun myChannels(t: Token): ApiResult<List<ChannelInfo>>
    suspend fun openSession(t: Token, meta: UploadMetadata, file: FileFacts): ApiResult<SessionUri>
    suspend fun sessionOffset(s: SessionUri, total: ByteCount): ApiResult<SessionProgress>
    suspend fun sendChunk(s: SessionUri, range: ByteRange, src: ChunkSource): ApiResult<SessionProgress>
    suspend fun videoStatus(t: Token, ids: List<YouTubeId>): ApiResult<List<VideoReport>>  // up to 50
    suspend fun recentUploads(t: Token): ApiResult<List<VideoReport>>   // reconciliation only
}
interface UploadQueue {
    fun observe(): Flow<List<UploadJob>>
    suspend fun enqueue(id: VideoLocalId, meta: UploadMetadata, trigger: Trigger): EnqueueResult
    suspend fun hold(id: JobId): HoldResult     // "Wait" on the review card
    suspend fun cancel(id: JobId): CancelResult
    suspend fun retry(id: JobId): RetryResult
}
interface VoicePrompts {                  // one contract for tones, phone voice and later voice packs
    suspend fun prepare(cue: Cue, locale: Locale, timeoutMs: Long = 300): PrepareResult
    suspend fun playToEnd(cue: Cue, onMark: (CountMark) -> Unit = {}): PlayResult  // Completed, Cancelled, Failed
    fun stopNow()
    val status: StateFlow<VoiceStatus>
}
interface VideoExporter { suspend fun saveCopy(id: VideoLocalId, to: ExportTarget): ExportResult }
interface Telemetry { fun event(e: AppEvent); fun error(e: AppError) }   // typed, no free text
interface StallMonitor { suspend fun <T> watch(op: OpSpec, block: suspend (Heartbeat) -> T): T }
```

`ApiResult` is a sealed type: `Ok(value, serverTime)`, `Retry(reason, after)`, `NeedsUser(reason)`, `Rejected(reason)`, `Unknown(code)`. Every `when` over a sealed type is exhaustive, so a new case fails the build.

`DeletePermit` can only be created by `DeletionPolicy` or by an explicit user delete. `Cue` in phase 1: `RECORDING_COUNTDOWN`, `RECORDING_STOPPED`, and one per setup step.

## 5. Recording

Full detail in [RECORDING.md](RECORDING.md).

```
Idle ─► Preparing ─► Ready ─► Countdown ─► Starting ─► Recording ─► Finalizing ─► Saved ─► Ready
            └► Blocked        └► Ready     └► Failed    └─(any stop)  └► Damaged / Failed
```

- "RECORDING" is shown only after CameraX says Start **and** bytes are above zero.
- All stop reasons (button, call, leaving the app, battery, storage, heat) go to one place. The first wins.
- A recording always ends in a saved state: Saved, Damaged (kept 30 days) or removed because it was empty.
- An expired sign-in does not block recording. Having no account or channel at all does (section 15.1).

## 6. Saving and the review card

The card shows thumbnail, title ("Video, 24 December, 3:15 PM"), description (may be empty), visibility, Made for Kids and the YouTube notice.

- **Auto-upload on:** a 10-second countdown with "Wait" and "Upload now". The job is queued at save time with `not_before` 10 seconds ahead, so it goes on if the user leaves.
  - "Wait" or touching a field moves the job `QUEUED → DRAFT` with compare-and-set. If the engine was first, the card shows "Uploading" with locked fields. An edit is never silently lost.
  - A held draft shows "Not uploaded yet" in the gallery and never goes by itself.
- **Auto-upload off:** nothing is sent until "Upload" is tapped.
- Public needs a second confirmation, here and in Settings.
- Title at most 100 characters, description at most 5000 **bytes** (UTF-8), no `<` or `>` **[V]**. Checked while typing. Metadata is fixed once the session opens. Later changes are made on YouTube.
- Videos recorded while the sign-in had expired keep the binding of that account and go on after the same channel signs in again.

## 7. Upload

### 7.1 State machine (saved in Room)

```
DRAFT ◄► QUEUED ─► PREFLIGHT ─► UPLOADING ─► PROCESSING ─► CONFIRMED
            ▲           │            │             │
            └─ WAITING(reason, notBefore) ◄────────┤        RECONCILING (did it arrive or not?)
                                                   └► REJECTED / NEEDS_USER(reason) / CANCELLED

Phone copy (separate, on the video row):  PRESENT ─► DELETE_DUE ─► DELETED
```

`WAITING` clears by itself: `NETWORK`, `WIFI`, `BATTERY`, `QUOTA`, `CHANNEL_DAILY_LIMIT`, `SERVER_RETRY`, `RECORDING_NOW`, `UPLOADS_PAUSED`, `ACCOUNT_SIGNED_OUT`.
`NEEDS_USER` needs a person: `SIGN_IN`, `PERMISSION_MISSING`, `NO_CHANNEL`, `VERIFY_FOR_LONG_VIDEO`, `FIX_DETAILS`, `FILE_DAMAGED`, `STALLED`, `SENT_ELSEWHERE`, `SENT_UNCONFIRMED`.

**No-duplicate rule:** `final_chunk_sent` is saved **before** the last chunk goes out. Once set, the job can never return to `QUEUED` or open a new session by itself, for any reason. It goes to `RECONCILING` or asks the user.

**Cancel** works until then. After it: "This video is already on YouTube. You can delete it there."

"Published on YouTube" is said only at `CONFIRMED`. Between the last byte and that point the text is "YouTube is preparing your video".

### 7.2 One upload, step by step

1. **Claim.** One transaction: state to `PREFLIGHT`, `run_epoch + 1`. All later writes by this run carry that epoch and fail if it changed.
2. **Preflight.** Token for the job's account. `channels.list(mine=true)` must return the bound channel, otherwise stop. Check length against `longUploadsStatus`, and that the file size is unchanged.
3. **Open a session** with explicit privacy, Made for Kids and `notifySubscribers=false`. Save the session address, encrypted, **before** sending data. Opening probably costs one of the 100 daily uploads **[LIVE]**, so an open session is always reused.
4. **Send 8 MiB chunks**, streamed from the file through a 64 KB buffer. Chunks are multiples of 256 KB and equal except the last **[V]**. Google advises against chunks unless they are needed **[V]**. We need them: they are our checkpoints when Android stops a job.
5. **After every interruption, ask YouTube** how much it has. Its answer wins. A 308 without `Range` means nothing arrived, so start at 0 **[V]**.
6. **Finished:** save the video ID in the same transaction that moves to `PROCESSING`. If the final reply is lost, asking the session again returns the original result **[V]**.
7. **Processing check** after 1, 2, 5, 15, 30 and 60 minutes, then every 6 hours. After 72 hours: check daily, keep the file, tell the user.

### 7.3 Expired session (404 **[V]**)

- **Final chunk never sent:** new session, start from zero. At most 2 new sessions per job per day, then `NEEDS_USER(STALLED)`, so a fault cannot eat the shared quota.
- **Final chunk sent, reply lost:** `RECONCILING`. Read recent uploads and match file name, exact size and length **[LIVE]**. One match: adopt it. Otherwise ask: "This may already be on YouTube. Upload again?"

### 7.4 Errors

| Response | Action |
|---|---|
| No network, timeout | `WAITING(NETWORK)` |
| 500, 502, 503, 504 | Backoff with jitter, 5 s to 1 h. Obey `Retry-After`, capped at 24 h. |
| 401 | Clear the cached token, try once with a new one, then `NEEDS_USER(SIGN_IN)` |
| 401 `youtubeSignupRequired`, or no channel | `NEEDS_USER(NO_CHANNEL)` with the channel guide |
| 403 `quotaExceeded` | App-wide quota. Wait until after midnight Pacific **[V]** plus up to 3 h at random. Offer the YouTube app (section 8). |
| 403 `rateLimitExceeded` | Backoff |
| 400 `uploadLimitExceeded` | The channel's own daily limit **[V]**. Wait 24 h. |
| 403 `forbidden` | Check scopes. If fine, explain that YouTube refused. No retry loop. |
| 403 `accessNotConfigured`, or 410 | Our API access is broken: "Uploads have stopped" screen (section 8.2) |
| 400 for title, description or metadata | `NEEDS_USER(FIX_DETAILS)` on that field |
| `failed` or `rejected` after upload | `REJECTED`, plain reason. **Keep the file.** |
| Anything unknown | Three tries, then stop, report, offer support |

Every waiting or failed state shows a plain sentence, what happens next, and one button. All of them say "Your video is safe on this phone".

### 7.5 Where the upload runs

One `UploadEngine` holds the logic. Android hosts only start and stop it.

| Situation | Android 14 and newer | Android 8 to 13 |
|---|---|---|
| User taps Upload, "Upload now" or Retry | UIDT job, scheduled while visible, no standby quota **[V]** | WorkManager long-running worker with a `dataSync` foreground service, started while visible |
| Auto-upload | Ordinary WorkManager job. Google says UIDT is not for automatic work **[V]**. | Same worker as above if the app is still visible, otherwise an ordinary job |
| Background retry, reboot, quota reset | Ordinary WorkManager job | Ordinary WorkManager job |

- An ordinary job is stopped after about 10 minutes, and total time depends on how recently the app was used: about 20 minutes per hour when active, but only 10 minutes a **day** and no network when rarely used **[V]**. Charging lifts this. Chunks make it safe, but slow.
- So if an automatic upload is still unfinished after 2 hours, one notification says "Your video is still uploading slowly. Open Camcorder to finish." One tap on **Finish now** starts a UIDT job.
- On Android 8 to 13 we still handle a refused foreground start by continuing as an ordinary job.
- Notification permission is asked at the first upload. If refused, all messages still appear in the app.
- **Stop in Task Manager** kills the process with no callback **[V]**. Next open: "Upload paused. Continue?"
- **Network:** Wi-Fi only by default. "Use mobile data" is a setting and a button on each waiting video. **Battery:** automatic uploads wait below 15% unless charging.

## 8. Quota and stopped uploads

### 8.1 Quota plan

1. Owner submits OAuth verification, then the Audit and Quota Extension Form. More than 100 a day needs the audit **[V]**.
2. Until approved: closed testing only, soft cap of 3 uploads per device per day. Expect 30 to 50 active users.
3. When quota runs out, videos wait safely. **"Send with the YouTube app"** shares the file there, which does not use our quota. Our job first moves to `NEEDS_USER(SENT_ELSEWHERE)` so it is not sent twice. On return we ask "Did it upload?". That file is never deleted automatically.
4. Other calls share 10,000 units a day **[V]**. We estimate about 10 per upload.

### 8.2 "Uploads have stopped"

Shown when either of these is true:
- three different jobs, over at least 1 hour, fail with "our access is broken" errors; or
- `https://mecres.com/camcorder/status.json` says so.

The file holds only a code from a fixed list (`OK`, `PAUSED`, `STOPPED`), a minimum app version and an expiry of at most 7 days. No free text, addresses or settings, so a tampered file can delay uploads but do nothing else. It is read at most once a day while the app is open, 4 KB limit. Unreadable means "carry on".

The screen offers **Save to phone gallery** and **Try again**. Saving warns: "Google Photos may back these up." On Android 10+ this needs no permission **[V]**. On 8 and 9 it uses the system file picker instead.

## 9. Accounts

**Connecting.** `AuthorizationClient` with the account picker. The reply does not say which account was chosen **[V]**, so we also ask for `openid email` and read the user info. Then `channels.list(mine=true)` gets the channel. Users can untick permissions **[V]**, so we check what was granted and explain what is missing.

**Every token call names the account** with `setAccount`. If the account is gone from the phone: `NEEDS_USER(SIGN_IN)`.

**No channel:** the guide opens YouTube. **Check again** and return to the app both re-check. **Use another account** is always there. No API can create a channel.

**Phone verification:** `longUploadsStatus` other than `allowed` shows the guide once in setup, with **Skip for now**. Re-checked before any long upload and when the user returns.

**Binding.** `bindingKey = HMAC-SHA-256(device secret, googleSub + channelId)`, stored with each video when it is saved. It recognises the same channel for 7 days after sign-out without keeping its identity, then it is erased. A video without a binding asks the user to choose. It is never guessed.

**Sign out or switch:**
1. If uploads are pending: "2 videos have not finished. **Finish first** / **Keep them on this phone** / Cancel".
2. State becomes `SIGNING_OUT` with a new account epoch. New chunks are refused, running calls are cancelled, and we wait up to 10 s for them to end. No lock is held.
3. One transaction: unsent jobs become `WAITING(ACCOUNT_SIGNED_OUT)`, fully sent ones `NEEDS_USER(SENT_UNCONFIRMED)`. Session addresses, channel name, picture, email, video IDs and links are erased.
4. `revokeAccess` and clear the token. Offline: "revoke pending", retried when online, with a link to Google's permissions page. The email needed for this is kept encrypted for at most 7 days.
5. Local videos stay. The app returns to the sign-in screen.

**Then:** the same channel within 7 days: unsent jobs continue, sent ones go to `RECONCILING`. A different channel: old jobs stay paused as "Recorded for another account", and **Upload to this account instead** creates a new job after a confirmation naming the channel.

**Access expired or removed at Google** (weekly for testers): `NEEDS_USER(SIGN_IN)` and one notification. Not restored: YouTube data and bindings are erased within 30 days.

## 10. Deleting the phone copy

`DeletionPolicy` gives a permit only when **all** are true:

1. The user chose deletion. The choice is copied onto the job, so changing the setting later never surprises anyone. No answer means Keep.
2. `uploadStatus == processed` and `processingStatus == succeeded`, no failure or rejection reason.
3. The video belongs to the bound channel, and its length matches ours within 2 seconds.
4. **24 hours have passed since that confirmation, by the `Date` header of Google's replies**, not the phone's clock.
5. A fresh check right before deleting gives the same answer. Offline, error, or a video missing from the reply means no deletion.
6. No lease: not playing, sharing or exporting. A share counts for 24 hours.
7. The video was not turned back to "keep" by the user in those 24 hours. The gallery offers **Keep on phone**.

Then: `DELETE_DUE`, delete the file, `DELETED` with the bytes really freed. A crash in between repeats the delete. Thumbnail, title and date stay. Playing opens YouTube.

**Timing.** The check runs in the 12-hourly maintenance job, or when the app is opened, so deletion happens *at least* 24 hours later, often a little more. We never promise an exact hour.

**Texts.** After upload: "On YouTube. The phone copy is removed after 24 hours." After deletion (phase 3): "Done. 240 MB of space is now free on your phone.", once, on the next calm screen. Several deletions are added together. Phase 1 already records the bytes, so no history is missing.

Setup says: **"We can't bring the original back from YouTube."**

**30-day rule.** A weekly job refreshes video status and channel details, 50 per call **[V]**. Anything not refreshed by day 28 is erased, including the link. The card then says "Open YouTube to find this video".

## 11. Storage and the risk of losing videos

- `allowBackup=false`, plus `dataExtractionRules` excluding everything in `cloud-backup`, `device-transfer` and `cross-platform-transfer`, plus `fullBackupContent` for Android 11 and older. All are needed **[V]**.
- No storage permission. A build check fails on `MediaStore` or `DCIM` outside `:platform:export` (and `:platform:imports` in phase 2).

**Uninstall.** An app cannot see its own removal **[V]**, and that deletes videos not yet on YouTube. So we warn earlier:
1. `hasFragileUserData=true`: Android asks whether to keep the app's data **[V]**, in its own words. Android 10+, varies by maker **[LIVE]**. On reinstall: "Welcome back. 3 videos are waiting."
2. **"Before you uninstall"** in Settings and Help: "3 videos are only on this phone", with Upload now, Save a copy, Continue to uninstall.
3. A custom "Manage space" screen replaces "Clear data" **[LIVE]**.
4. The home banner "3 videos are not on YouTube yet", and one notification after 3 days, then at most weekly. It is withdrawn when the count reaches zero.
5. **Save a copy** uses the system file picker.

## 12. Gallery, player and sharing

- **Paged list** from Room. Each item has a thumbnail (about 40 KB, made once), length, date and one status in words. Phase 1 has one list. The Google Photos tab arrives in phase 2.
- **Play:** the local file in our player, otherwise open YouTube. We do not embed a player, because private videos generally fail in embeds **[U]**.
- **Share:** *Send the link* (private: "Only you can open this link") or *Send the video file* through `FileProvider`. Android is ending automatic read access for shares (announced for Android 18), so we always set `FLAG_GRANT_READ_URI_PERMISSION` **[V]**.
- **Delete** says exactly what goes: "This removes it from your phone. It stays on YouTube." or "This is the only copy." During an upload: cancel first, wait, then delete.

## 13. Data model (Room)

```
video        id (UUID) PK, source (CAMERA; later PHONE|GPHOTOS|DOWNLOAD), created_wall, duration_ms, size_bytes,
             width, height, has_audio, quality, ratio, binding_key?,
             file_state (RECORDING|READY|DAMAGED|DELETE_DUE|DELETED), stop_reason, title, description,
             thumb_name, freed_bytes?, version
upload_job   id PK, video_id FK, binding_key, state, reason, not_before_wall, attempt, run_epoch,
             privacy, made_for_kids, delete_after_upload,        -- NOT NULL, copied when queued
             session_uri_enc, sessions_opened, chunk_size, confirmed_offset, final_chunk_sent,
             youtube_id, returned_privacy, yt_refreshed_server, confirmed_server, trigger, version
             UNIQUE(video_id) WHERE state is active               -- one live job per video
account      single row: epoch, binding_key, sub_enc, email_enc, channel_id, channel_title, long_uploads,
             state (ACTIVE|NEEDS_SIGN_IN|NO_CHANNEL|SIGNING_OUT|REVOKE_PENDING), yt_refreshed_server
consent      id, kind (PRIVACY|AUTO_UPLOAD|YT_NOTICE|REPORTS), value, text_version, locale, accepted_wall
counter      name PK, day, count, last_wall                       -- soft caps, once-only messages, report caps
```

- All sizes and times are 64-bit. `CHECK` constraints reject negative sizes and an offset above the size.
- Room cannot declare a partial unique index, so a callback creates it, covered by a test.
- State changes use `UPDATE … WHERE id=? AND state=? AND version=?`. Zero rows changed means someone else was first: read again.
- Every released version's migration is tested. Destructive migration is forbidden, because rows point at people's only copies.
- Corrupt database: set it aside, scan the vault, list every video as "On this phone, not sent by itself". A file is never deleted because a row is missing.
- DataStore: visibility, kids, auto-upload, delete, sounds, quality, shape, silence calls, mobile data, reports switch, theme, display size, setup step. A separate `call_silence` record holds the marker from RECORDING.md section 7.

## 14. Reliability in one page

Full rules, mechanisms and tests are in [RELIABILITY.md](RELIABILITY.md).

| Need | Mechanism |
|---|---|
| No races | One owner per thing, compare-and-set in Room, epochs that shut out late results |
| No deadlocks | No lock across network, disk copy or user wait. Fixed order for the few short locks. |
| Stalls broken | Every long operation reports progress. No progress: cancel, retry once, then a visible Retry button. |
| Killed or rebooted | Saved state before every action, startup recovery, 12-hour maintenance job |
| No duplicates | `final_chunk_sent`, one live job per video, reconciliation |
| Offline | Everything except sign-in, sending and support works. Waiting has a reason and an end. |
| Efficiency | No timers when idle, streamed files, paged lists, uploads pause while recording |

## 15. Setup, settings, reports and support

### 15.1 Setup

| Step in the demo | Phase 1 | Notes |
|---|---|---|
| `intro1` Record. It goes to YouTube. | 1 | Language picker appears in phase 4 |
| `introsave` Save space on your phone | hidden | Phase 2 |
| `introgp` Free up Google Photos | hidden | Phase 2 |
| `intro2` Private by design | 2 | |
| `privacy` Terms and reports | 3 | Accept, then camera and microphone permission |
| `signin` YouTube, channel, phone verification | 4 | Mandatory. Verification can be skipped. |
| `choices` Visibility, kids, auto-upload, delete | 5 | Nothing preselected. Next is off until all four are answered. |
| `existing` Videos already on the phone | 6 | Phase 1 shows only "Try a 5 second test first". The test is never uploaded. |
| `notice` Experimental app | 7 | |

- The position is saved, so a kill returns to the same step. Every step has **Listen** (phone voice in phase 1, hidden if the phone has none).
- Without Play services, sign-in cannot work. Say so plainly: "This phone does not have Google services, which Camcorder needs."
- **The primary button is pinned and visible on every screen**, at 320 dp width, font scale 2.0, landscape and split screen. The text above it scrolls. A layout test checks this for every screen.

### 15.2 Settings

As in the demo: display size, theme, sounds, quality, shape, silence calls, visibility, auto-upload, delete after upload, mobile data, account, reports switch, privacy, terms, Google permissions, "Before you uninstall", help, replay setup.

### 15.3 Usage statistics and crash reports

| Region | Before Accept | After Accept |
|---|---|---|
| EEA, UK, or unknown | Nothing sent | Switch shown on the privacy step, **off** until turned on |
| Elsewhere | Nothing sent | **On**, stated on the privacy step, turned off in Settings |

- One switch for both PostHog and Sentry. Off stops both at once and deletes what is still queued on the phone.
- Region is worked out on the phone from SIM country, network country and language region. **Any** sign of the EEA or UK gives the strict rule. No location, no IP lookup.
- The user's own choice is final. Travel or a new SIM never changes it.
- Sending a support ticket or feedback is the user's own act and works with the switch off.

### 15.4 Help & support

Native screens from `:designsystem`: FAQ, **Contact Support** (Mecres support relay), **My tickets**, **Send Feedback** (PostHog survey), and the happy/angry row. Categories, limits and sending rules follow `Mecres-Support-Relay/docs/FEEDBACK.md`.

- Every feedback response carries `app_version`, `os_version` and `locale`. The copied client already does this.
- The relay needs a `camcorder` entry in `APPS`. It has no `locale` field for tickets. That is optional, because the requirement is about feedback.
- Offline: the draft is kept and the button says "Try again when online". Nothing is sent later without the user.
- We never add names, YouTube details or video titles.

### 15.5 Telemetry events

PostHog EU project 413958. Sentry uses this product's own project. Automatic start is off for both SDKs, so nothing starts before Accept.

| Event | Properties | Trigger |
|---|---|---|
| `setup_step_done` | step | user |
| `recording_started`, `recording_saved` | quality, ratio, duration bucket, stop reason | user |
| `upload_finished`, `upload_failed` | size bucket, attempts, reason | **not user-triggered** |
| `upload_waiting` | reason | **not user-triggered** |
| `call_silence` | result | user |
| `uninstall_help_opened`, `contact_support_clicked`, `send_feedback_clicked` | count bucket | user |
| `stall_broken` | operation kind | **not user-triggered** |

Never sent: titles, descriptions, file names, video or channel IDs, links, email, tokens, session addresses, screenshots, session replay. Flood limits for the non-user events are in RELIABILITY.md section 8.

## 16. Versions and releases

`versionName` is the date, `yyyy.mm.dd`. `versionCode` is raised by hand. Both kinds of release notes are written. The packaged release build is what gets tested, installed from the bundle, not a debug build. Security scans, manual review of the units marked R, and the Play Data safety form come before each public release.

## 17. Demo changes needed first

Project rule: the demo changes and is approved before the app. Applied to the demo on 2026-12-24, awaiting owner review. Line numbers refer to the demo before the change.

| Where | Now | Needed |
|---|---|---|
| Choices, delete question (line 467) | "Yes deletes our copy once YouTube has it." | "Yes deletes our copy 24 hours after YouTube has it. We can't bring the original back from YouTube." |
| Spoken text for that step (456) | "delete the phone copy after upload" | "delete the phone copy a day after upload" |
| Review card after upload (669) | "Deleted from this phone, as you chose." | "On YouTube. The phone copy is removed after 24 hours." |
| Upload finishing (700) | Copy is gone and space is freed at once | Copy stays. Add a presenter button "24 hours later" that removes it and shows the message. |
| Gallery status (716) | "On YouTube only" right after upload | "On YouTube. Phone copy removed after 24 hours", then "On YouTube only". Add **Keep on phone**. |
| Ease survey (`freedLine`, 755 to 758) | Contains the space-freed line | Remove it. The message comes a day later by itself. |
| Settings row "Delete after successful upload" | "From this phone" | "24 hours after YouTube has it" |
| Situation "First upload frees space" | One step | Split into "First upload" and "24 hours later" |
| Downloaded files dialog (577), phase 2 | "once their upload is successful" | Add "24 hours after", so there is one rule everywhere |
| "Published on YouTube" | At the last byte | "YouTube is preparing your video", then "Published" |
| Review card | No description field | Add an optional description. YouTube requires it. |
| Contact Support, Send Feedback (807) | Pretend web page, `mecres.com/support` bar | Native form |
| Leaving the app while recording | Not shown | "We saved your video when you left the app." |
| Slow automatic upload | Not shown | "Open Camcorder to finish" and **Finish now** |

## 18. Is a backend needed?

Not now. It would help share quota fairly and check for abuse with Play Integrity. Consider it only if quota stays scarce after the audit. It would hand out upload permits and hold no tokens, videos or titles.

## 19. Decisions still open for the owner

| # | Question | Recommendation | Blocks |
|---|---|---|---|
| Q1 | The happy path asks only happy users for reviews. Google forbids asking an opinion before the rating card, and Capterra forbids choosing reviewers by mood. | Keep the smiley as feedback only. Later, ask **everyone** for the Play rating at a neutral moment, whatever they answered. Drop Capterra. Details in PHASES-2-TO-4.md section 5. | Phase 3 |
| Q2 | Listing all phone videos needs `READ_MEDIA_VIDEO`, which Google restricts to apps that cannot use the system picker. | Use Android's own video picker. No permission, no declaration. The demo's "Allow Camcorder to see the videos" goes away. | Phase 2 |
| Q3 | Approve the wording and field changes in section 17. | Approve | Phase 1 screens |

## Owner approvals 2026-12-24 (after the design update)

- Demo changes in section 17: approved.
- Licence: shared design-system code copied from WhiteBear becomes public under this repo's AGPL-3.0: accepted. Strip its analytics tokens during the copy.
- Q2 (section 19): use Android's system video picker; no `READ_MEDIA_VIDEO`.
