# Recording in detail

Part of [ARCHITECTURE.md](ARCHITECTURE.md). Phase 1. Marks: **[V]** checked in official docs, **[LIVE]** must be proven on a device first, **[U]** not verified.

**In one paragraph:** one controller owns the camera and handles one command at a time. Sounds never overlap the open microphone. "RECORDING" appears only when bytes are really being written. Anything that interrupts a recording stops it and saves it.

## 1. State machine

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

## 2. Keeping prompts out of the recording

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
- **Voice not available:** use tones, never delay or block recording. Phase 1 uses the phone's own English voice if it is already warm, otherwise tones. Recorded voices arrive in phase 4. For the phone voice, "done" comes from its progress callback, which may fire before the speaker is silent, so the guard gap there is 800 ms **[LIVE]**.
- **"Recording stopped" is skipped when our screen is no longer visible.** Android 17 silences background audio without an error, and Android 15 refuses audio focus to background apps **[V]**. The saved message on return replaces it.
- **Volume at zero:** show "Your phone's sound is off". The big numbers and a vibration (before the start only) still guide the user.
- **Other sounds:** we hold exclusive audio focus while recording, which pauses music and discourages notification sounds. We cannot silence everything.
- **TalkBack** speech would be recorded, so the timer is not announced during recording, and tap sounds are off on this screen.
- **Finalize does not arrive in 10 s:** no "stopped" voice, show "Checking your video…", and keep waiting. The file may still be being written, so nothing is deleted, moved or uploaded and Record stays disabled while CameraX holds it. A late Finalize is accepted normally. Recovery (section 4) runs only when Finalize reports an error, or on the next process start.
- Where `mustPlayShutterSound()` is true (Android 13+), the system video sound plays before the microphone opens, followed by a fixed wait, and it cannot be turned off **[LIVE]**.

## 3. Limits

- **Space:** before recording, estimate minutes left at the chosen quality and show it when under 30. Set a file size limit that leaves 300 MB, so the phone never fills completely. A file stopped by this limit is valid **[V]**. Refuse to start unless 3 minutes at the chosen quality fit above that reserve, and never under 500 MB free. That is about 1.3 GB free for 4K. If a lower quality would fit, offer it: "Record in HD instead?"
- **Length:** YouTube allows 15 minutes unless the channel is verified. We read `longUploadsStatus` **[V]**. If it is not `allowed`, show a gentle note at 13:00 but **do not stop**. Losing the end of a school play is worse. The file waits as "Needs YouTube verification" with the verification guide, and uploads afterwards (owner decision). Splitting into parts can come later.
- **Quality and shape:** see section 5.

## 4. Interruptions

| Event | Behaviour |
|---|---|
| Home, screen off, another app, incoming call screen | Stop and save (owner decision). We do not record in the background: it is safer for privacy and simpler to understand. No camera or microphone foreground service is needed. On return: "We saved your video when you left the app." |
| Phone rings as a small pop-up, not answered | Recording continues. A ringing call is not an active call, so we keep the microphone **[V][LIVE]**. The ringtone may be heard in the video unless calls are silenced (section 7). |
| Call answered from a small pop-up | Android gives the microphone to the call and we get silence **[V]**. Detect it, stop and save, no spoken prompt during the call. |
| Already in a call when starting | "Finish your call first, so your video has sound." |
| Screen timeout | Screen stays on while recording. |
| Rotation | Orientation is locked from countdown to stop. With target SDK 36, screens 600 dp and wider ignore the lock **[V]**, so STOP, the timer and the recording itself must survive a resize or an activity recreate **[LIVE]**. |
| Camera taken by another app, or overheating | CameraX finalizes with "source inactive" and the file is usable **[V]**. Save it and explain. |
| Battery at 5% | Stop and save while there is still power to write the file. Warn at 10%. |
| Storage full | Limit reached: save. "Insufficient storage": the file may or may not exist **[V]**, so inspect it. |
| Camera permission refused | Explain screen with a Settings button. |
| Microphone refused | Ask: "Record without sound?" Never record silently without saying so. |
| Permission removed while recording | Android kills the app. Recovery handles it. |
| Double tap on the button | Taps within 600 ms of a state change are ignored. The state machine also rejects them. |
| App crash, kill, dead battery | Next launch finds rows in `RECORDING` with no live session and inspects the file. Playable: "We rescued a video." Damaged: keep it for 30 days, offer retry and support. Empty: remove the row. |

## 5. Video quality and shape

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
- A background worker gets about 10 minutes at a time (ARCHITECTURE 7.5), so a long 4K video may need several turns. Chunks make this safe, only slower.
- With "delete after upload", the 24-hour wait (ARCHITECTURE section 10) means a day of 4K stays on the phone. The gallery shows space used.
- 4K heats the phone. On a severe thermal warning during recording, show "Phone is getting hot". If the camera then stops, section 4 saves the file. We do not change quality mid-recording.
- Files above 4 GB must be proven to finalize, recover after a crash, play and upload **[LIVE]**.

**Shorts.** YouTube treats a square or vertical video of up to 3 minutes as a Short **[V]**. Both shapes the owner asked for are vertical when the phone is upright, so most short clips will appear as Shorts. Visibility still applies. We keep 9:16 as the default (owner decision) and explain it once. Settings and the first review card say: "Upright videos up to 3 minutes appear as Shorts on YouTube. Hold the phone sideways to avoid this."

## 6. Full screen while recording

- **Enter at Countdown**, not at Recording, so nothing moves at the moment recording begins. `WindowInsetsControllerCompat.hide(systemBars())` with `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`: an edge swipe shows the bars briefly over our content, then they hide again **[V]**. This also makes accidental exits harder.
- **On screen, always:** timer, "RECORDING" with the blinking dot, the red border, and STOP. They never fade or auto-hide. Gallery, settings and other controls are removed.
- **Placement:** STOP and the timer use the insets the bars *would* take (`systemBarsIgnoringVisibility`, display cutout, gesture area). So they do not jump, and a returning bar or a camera hole never covers them. STOP is at least 88 dp and the timer has a solid backing.
- **Preview** is fitted, not cropped, so the user sees the true frame. Controls use the empty bands where there are any.
- **Bars return** at Finalizing, Cancel, Failed and on every exit path. Visibility is derived from `RecordingState` in one place, never toggled by buttons. It is applied again when the window regains focus, because dialogs and pop-ups can bring the bars back.
- **Back** (Compose `BackHandler`, because target SDK 36 no longer calls `onBackPressed` **[V]**) during recording asks "Stop recording?" (Stop / Keep recording) while recording continues. Home stops and saves (section 4).
- Split screen and desktop windows may keep a caption bar **[V]**. The layout must still show STOP and the timer in the smallest window.
- Android may show its own "Viewing full screen" hint the first time. The hidden bars are first used in the setup test recording, so the hint appears there **[LIVE]**.

## 7. Silencing calls while recording

**Goal:** a ringing phone does not disturb or end a recording. **Off by default** (owner decision), offered in Settings and once after a call has interrupted a recording. It can hide an urgent call, so it must be a clear choice.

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
| The phone app covers the screen without being answered | Same as leaving the app: stop and save (section 4). Whether "alarms only" always prevents this must be tested per phone maker **[LIVE]**. |
| Internet calls (WhatsApp and others) | Their notification is suppressed too. Full-screen behaviour differs by app **[LIVE]**. |

An active call is detected with `AudioManager.getMode()` and "source silenced" in CameraX's audio status **[V]**, so `READ_PHONE_STATE` is not needed.

**Text on the switch:** "Silence calls while recording. Your phone will not ring for anyone, even in an emergency, until you stop. Alarms still work."

**Google Play.** We found no Play rule that names Do Not Disturb access. The general rules apply: it must serve a feature described in the store listing, be asked for in context, be the minimum needed, and leave the app usable if refused **[V]**. The design meets these. We request no Call Log, SMS or phone permission, so those restricted policies do not apply. Recheck the policy before submission.
