# Verification

Part of [ARCHITECTURE.md](ARCHITECTURE.md). Nothing here has been run yet: there is no code.

## 1. Walk-throughs

Each one is an automated test against the fake YouTube server, except those marked **phone**.

| # | Scenario | Trace | Result |
|---|---|---|---|
| W1 | Normal, auto-upload and delete on | Ready → countdown → Recording → Saved → 10 s → PREFLIGHT → UPLOADING → PROCESSING → CONFIRMED → 24 h → fresh check → deleted | One video, right privacy, copy removed last |
| W2 | Phone dies while recording (**phone**) | Row is `RECORDING` → next start inspects → playable | "We rescued a video" |
| W3 | App killed at 60% | Session in Room → new run, new epoch → ask YouTube → continue | No restart, no duplicate |
| W4 | Last reply lost | `final_chunk_sent` → ask session → original result | No duplicate |
| W5 | W4, and the session expired | RECONCILING → match: adopt. None: ask. | No silent duplicate |
| W6 | A has 2 pending, user switches to B | New account epoch → chunk refused → jobs paused → B connects → bindings differ | Nothing reaches B unless confirmed |
| W7 | Google account with two channels, the other one is picked | Channel differs → `Mismatch` | Correct channel only |
| W8 | Quota used up | 403 → after midnight Pacific plus random delay | Video safe, user informed |
| W9 | Processing fails | REJECTED → no permit | File kept |
| W10 | Offline for a week | WAITING → network → preflight → upload | Works |
| W11 | Delete tapped while uploading | Cancel → run ends → leases zero → delete | No half state |
| W12 | Stop tapped as a call arrives | First reason wins | One file, one event |
| W13 | Channel forces private | Returned privacy differs → shown | No false promise |
| W14 | Offline sign-out | Local purge, revoke later | Access ends, user told |
| W15 | A signs out during processing, then returns | `SENT_UNCONFIRMED` → RECONCILING | No duplicate |
| W16 | Quota out, user sends with the YouTube app | `SENT_ELSEWHERE` → retry skips it | No duplicate |
| W17 | Auto-upload, user leaves after 3 s | Ordinary job → stopped at about 10 min → continues → "Finish now" after 2 h | Slower, but arrives |
| W18 | Cancel during the countdown | `Cancelled` → Ready | Never records after Cancel |
| W19 | Phone rings, silence on, not answered (**phone**) | Rule on → no sound → Stop → rule off → voice | One full video |
| W20 | Killed while recording with silence on (**phone**) | Marker → alarm within about 15 min → rule off | Phone rings again |
| W21 | User changes DND while recording (**phone**) | Only our rule changes | User's choice stays |
| W22 | User answers the call (**phone**) | In-call → stop → save → rule off → no voice | Video saved up to the call |
| W23 | 4K saved, front camera has no 4K (**phone**) | Step down, same shape, one-line note | Setting kept |
| W24 | Uninstall, keep data, reinstall (**phone**) | Recovery finds rows and files | "Welcome back" |
| W25 | Phone clock set one year ahead after upload | Deletion compares Google's time | Not deleted early |
| W26 | Video removed on YouTube within 24 h | Fresh check: missing from the reply | Copy kept, user told |
| W27 | UIDT job and worker start together | Second `tryLock` fails and ends | One session |
| W28 | Network accepts data but nothing moves | No bytes for 60 s → cancel → ask offset → continue | No endless spinner |
| W29 | Second stall in the same job | `NEEDS_USER(STALLED)` | Retry button |
| W30 | Tester's sign-in expires after 7 days | 401 → `SIGN_IN` → signs in → same binding → continues | Nothing lost |
| W31 | New recording saved at the moment the drain loop ends | Re-read before release, plus appended work | Uploaded, not forgotten |
| W32 | 20-minute video, channel not verified | `VERIFY_FOR_LONG_VIDEO` → user verifies → re-check | Uploads afterwards |
| W33 | Phone full during recording (**phone**) | Size limit → save → low-space banner | Valid file, database still works |
| W34 | User leaves the app while recording (**phone**) | Stop and save, no voice | Message on return |
| W35 | Reports switched off | Both SDKs stop, queues erased | Proxy sees no further traffic |
| W36 | Phone in the UK with a US SIM | Any sign of EEA or UK → strict rule | Off by default |
| W37 | App rarely opened, Android 14+ | Rare bucket, no network → waits → app opened → continues | Safe, honest message |
| W38 | Uploads stop working for everyone | Three jobs over an hour, or the status file → "Uploads have stopped" | Save to gallery offered |

## 2. Tests

- **Pure logic:** every state and event pair, including illegal ones. `DeletionPolicy` as a full truth table. Fake clocks.
- **Property tests:** random mixes of kill, network loss, sign-out, switch, clock change and retry. Always true: never sent to an unbound channel, never deleted without a permit, never two videos from one recording without the user's yes.
- **Fake YouTube** (MockWebServer): 308 with and without `Range`, lost reply, 404, every error in ARCHITECTURE 7.4, slow, silent and cut connections, login-page HTML.
- **Races:** controlled coroutines, no sleeps. **Room:** migrations, corruption, kill between every pair of steps.
- **Audio (phone):** loud prompts on speaker and Bluetooth must not be in the recorded track.
- **UI:** every screen at 320 to 448 dp and tablet, font 1.0 to 2.0, light and dark, landscape, split screen, TalkBack, animations off. The primary button is visible in each. Five seniors: "Is it recording right now?"
- **Repo:** gitleaks clean, a clone without keys builds, a release build without keys fails.
- **Release build:** the signed bundle is installed and W1 to W4 are run on it.

**Phones:** Pixel 8 Pro (Android 17) and Xiaomi (Android 16) are available. Still needed: a Samsung, and a slow phone with Android 8 to 10. Until then those results are unknown.

## 3. Prove first (spikes, before feature work)

| # | Question | If the answer is no |
|---|---|---|
| S1 | Is the file playable after a kill while recording? | Record in short segments, or accept the loss and say so |
| S2 | Does `fileDetails` show our file name and size, and how soon? | Always ask the user in RECONCILING |
| S3 | When exactly is the 1-in-100 quota charged: at session start or at the end? | Tighten the new-session limit |
| S4 | Do token calls work in the background, and keep the same channel for accounts with several? | Pause and ask the user to open the app |
| S5 | Guard gap on speaker and Bluetooth, and for the phone's own voice | Longer gap, or tones only |
| S6 | Keep-data and manage-space on Xiaomi and Samsung | Drop the promise, keep reminders |
| S7 | Does "alarms only" keep the call screen away? Does the rule survive kill, force stop, reboot? | Keep the feature hidden on failing phones |
| S8 | Does `isSessionConfigSupported` match real binding? | Bind for real once per option and remember |
| S9 | 4K over 4 GB: finalise, recover, upload | Cap file size |
| S10 | UIDT and ordinary jobs on Android 16 and 17, screen off, 1.3 GB over Wi-Fi | Adjust section 7.5 |
| S11 | Which host does the session address use? | Adjust the allow-list |
| S12 | Is the resumable session still valid after 1 and 6 days? | Adjust waiting texts |

S1, S3, S4, S5 and S10 can change the design. Do them first. S3 uses real quota: about 5 uploads.

## 4. Claims not verified

| Claim | Where used | How to settle |
|---|---|---|
| Media3 muxer keeps data after a crash | Recording | S1 |
| Session address lifetime and quota moment | Upload | S3, S12 |
| `AuthorizationClient` with brand accounts and several channels | Accounts | S4 |
| `FOREGROUND_SERVICE_DATA_SYNC` not needed if never used on Android 14+ | Manifest | Merged manifest, Play Console |
| Private videos do not play in embeds | Gallery | One manual try |
| `hasFragileUserData` behaviour per phone maker | Uninstall | S6 |
| Capterra's rules and whether it lists consumer apps | Phase 3 | Read its current guidelines |
| Deleting a video chosen with the Android picker | Phase 2 | Spike in phase 2 |
| Photos Picker return to the app, and resumed downloads | Phase 2 | Spike in phase 2 |
| Hybrid post-quantum TLS with Google | Security | Measure |
| All efficiency budgets | Reliability | Measure on the release build |

## 5. Sources (official, read 2026-12-23 and 24)

[videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert) · [videos resource](https://developers.google.com/youtube/v3/docs/videos) · [videos.list](https://developers.google.com/youtube/v3/docs/videos/list) · [channels](https://developers.google.com/youtube/v3/docs/channels) · [errors](https://developers.google.com/youtube/v3/docs/errors) · [resumable upload](https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol) · [quota costs](https://developers.google.com/youtube/v3/determine_quota_cost) · [quota and audits](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits) · [revision history](https://developers.google.com/youtube/v3/revision_history) · [API Terms](https://developers.google.com/youtube/terms/api-services-terms-of-service) · [Developer Policies](https://developers.google.com/youtube/terms/developer-policies) · [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality) · [scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification) · [Android authorization](https://developer.android.com/identity/authorization) · [UIDT jobs](https://developer.android.com/develop/background-work/background-tasks/uidt) · [service timeouts](https://developer.android.com/develop/background-work/services/fgs/timeout) · [Auto Backup](https://developer.android.com/identity/data/autobackup) · [CameraX releases](https://developer.android.com/jetpack/androidx/releases/camera) · [recording errors](https://developer.android.com/reference/androidx/camera/video/VideoRecordEvent.Finalize) · [sharing audio input](https://developer.android.com/media/platform/sharing-audio-input) · [application manifest](https://developer.android.com/guide/topics/manifest/application-element) · [Intent, package removed](https://developer.android.com/reference/android/content/Intent#ACTION_PACKAGE_REMOVED) · [CameraX video](https://developer.android.com/media/camera/camerax/video-capture) · [Recorder.Builder](https://developer.android.com/reference/androidx/camera/video/Recorder.Builder) · [CameraInfo](https://developer.android.com/reference/androidx/camera/core/CameraInfo) · [immersive mode](https://developer.android.com/develop/ui/views/layout/immersive) · [Android 15 changes](https://developer.android.com/about/versions/15/behavior-changes-15) · [NotificationManager](https://developer.android.com/reference/android/app/NotificationManager) · [AutomaticZenRule](https://developer.android.com/reference/android/app/AutomaticZenRule) · [call screening](https://developer.android.com/develop/connectivity/telecom/dialer-app/screen-calls) · [Play permissions policy](https://support.google.com/googleplay/android-developer/answer/16558241) · [YouTube bitrates](https://support.google.com/youtube/answer/1722171) · [Shorts](https://support.google.com/youtube/answer/15424877) · [Sentry DSN](https://docs.sentry.io/concepts/key-terms/dsn-explainer/) · [PostHog Android](https://posthog.com/docs/libraries/android) · [GitHub secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

Added 2026-12-24: [Android 16 changes](https://developer.android.com/about/versions/16/behavior-changes-all) · [Android 17 changes](https://developer.android.com/about/versions/17/behavior-changes-all) · [job limits by bucket](https://developer.android.com/topic/performance/power/power-details) · [target API rule](https://developer.android.com/google/play/requirements/target-sdk) · [in-app review](https://developer.android.com/guide/playcore/in-app-review) · [photo picker](https://developer.android.com/training/data-storage/shared/photo-picker/standard) · [media storage](https://developer.android.com/training/data-storage/shared/media) · [documents](https://developer.android.com/training/data-storage/shared/documents-files) · [photo and video permission policy](https://support.google.com/googleplay/android-developer/answer/14115180) · [Photos Picker API](https://developers.google.com/photos/picker/guides/sessions) and [media items](https://developers.google.com/photos/picker/guides/media-items) · [ZIP path traversal](https://developer.android.com/privacy-and-security/risks/zip-path-traversal) · [OAuth testing mode](https://support.google.com/cloud/answer/15549945)

The 15-minute rule comes from the `longUploadsStatus` docs.
