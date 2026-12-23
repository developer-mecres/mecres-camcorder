# Reliability

Part of [ARCHITECTURE.md](ARCHITECTURE.md). Each rule has a mechanism and a test. Marks: **[V]** official docs, **[LIVE]** prove on a device, **[U]** not verified.

## 1. No races, no deadlocks

| # | Rule | Mechanism | Test |
|---|---|---|---|
| C1 | One owner per thing | `RecordingController` owns the camera, `UploadEngine` sessions, `VideoVault` files, `AccountManager` tokens, `CallSilencer` the DND rule. Others send requests and observe. | Module dependency check |
| C2 | Recording commands run one at a time | One coroutine reads a bounded channel (16). **Stop does not use the channel:** it is an atomic "first reason wins" field the coroutine always sees, so a full channel can never lose a Stop. | 1,000 random orders of start, stop, call, background |
| C3 | One upload at a time | A process-wide `Mutex` taken with `tryLock` around the drain loop. A second host sees it is busy and ends. All hosts run in one process. | UIDT and worker started together: one session opened |
| C4 | Late results do nothing | Each run has an epoch: `run_epoch` for uploads, account epoch, countdown number. Every write checks it in SQL. | Freeze a run, start another, release the first: its write changes 0 rows |
| C5 | **No lock across network, file copy, camera calls or user waits** | Locks protect only memory changes and one database transaction. Sign-out uses an epoch and cancellation, not a lock. | Lint rule: no `suspend` network, vault copy or camera call inside `withLock` |
| C6 | Fixed lock order: account, then job, then file | Few places need two. `OrderedLock` in debug and test builds throws on a wrong order. | Unit test, and all tests run with it on |
| C7 | Every wait ends | `withTimeout` on every lock, join and callback bridge. No `runBlocking` outside tests. No `GlobalScope`. | detekt rule |
| C8 | Database first, then action, then result | Every action is safe to repeat | Kill between every pair of steps |
| C9 | Files are leased | Play, share, upload and export hold leases. Delete waits for none, for at most 10 s, then tries later. Share leases are saved with an end time, so they survive a restart. | Delete against play |
| C10 | No lost wake-ups | After its loop finds nothing, the drain re-reads the database **before** releasing the mutex, then once after. New work uses `APPEND_OR_REPLACE`. The 12-hour maintenance job is the last net. | Enqueue at the exact moment the drain ends |
| C11 | Main thread stays free | No disk or network on main. StrictMode with `penaltyDeath` in debug. | StrictMode in UI tests |
| C12 | Bounded threads | IO limited to 4, one thread for the camera, one for the stall monitor | Thread count test |

Cancellation is never swallowed: `CancellationException` is always rethrown (detekt rule).

## 2. Detecting and breaking stalls

`StallMonitor.watch(OpSpec(kind, noProgressMs, hardLimitMs), block)` wraps every long operation. The block reports a heartbeat when it makes **real** progress. The monitor checks every 5 seconds on its own thread, with `elapsedRealtime`, and **runs only while something is being watched**, so an idle app has no timer.

| Operation | Progress means | No progress for | Then |
|---|---|---|---|
| Upload chunk | Bytes leaving the socket | 60 s | Cancel the call, ask YouTube for the offset, continue. |
| Upload job | Offset confirmed by YouTube goes up | 30 min while online | Restart that job once. Second time: `NEEDS_USER(STALLED)` with Retry. |
| Any other API call | none | 30 s limit | Cancel, normal retry rules |
| Token request | none | 30 s limit | `WAITING(NETWORK)`, not "sign in again" |
| Countdown and voice | Marks | 8 s limit | Tones, then record |
| Camera start | Bytes written | 5 s | Stop, "Recording did not start. Try again." |
| Recording | Recorded time or bytes go up | 10 s | Stop and save what exists |
| Finalize | Event arrives | 10 s | "Checking your video…". Never delete. Record stays off until it ends or the app restarts. |
| Database transaction | none | 10 s limit | Report, show Retry |
| Export, thumbnail, later unzip | Bytes | 60 s | Cancel, remove the partial output, Retry |

**Steps when something stalls:**
1. Cancel it and wait 5 seconds.
2. If it has not ended, raise its epoch. It may finish later but can no longer write anything. Then start one replacement.
3. If the replacement stalls too, stop trying and show one sentence and one button.

**Limits on our own repairs:** one restart per job per hour, three per day. Repair touches one job, never the whole queue, never the whole app. We never delete a file or a row as a repair, and an unclear check counts as "do nothing".

**Hung native code** (camera, codec) cannot be cancelled. We release our references, mark the camera unavailable and say "Please close and reopen Camcorder". We do not kill our own process, because another video may still be finalising.

**Main thread:** Sentry's ANR reports, plus `ApplicationExitInfo` read at the next start.

**Tests:** a fake server that accepts a connection and never reads, a fake camera that never finalises, a lock held for ever. In each, the screen has a working button within the time above.

## 3. Process death, reboot and Android's limits

### 3.1 What Android does

| Limit | Effect on us |
|---|---|
| Ordinary jobs stop after about 10 minutes **[V]** | Chunks are checkpoints. `onStopped` cancels the call at once. |
| Time also depends on use: Active about 20 min per hour, Working set 10 min per 4 h, Frequent 10 min per 12 h, Rare 10 min per day **without network**, Restricted once a day without network **[V]** | An automatic upload can take days on a phone where the app is rarely opened. We say so and offer **Finish now**. Charging lifts the limits except for Restricted **[V]**. |
| UIDT must be scheduled while visible, and must show a notification **[V]** | Scheduled in the tap handler. If scheduling fails, fall back to WorkManager. |
| `dataSync` service: 6 h per 24 h when targeting Android 15+, on Android 15+ **[V]** | Does not apply: we use that service only on Android 8 to 13. `onTimeout` is still handled in case WorkManager starts one. |
| Android 16+: jobs run beside a foreground service use up quota as well **[V]** | Another reason not to use one there |
| No `dataSync`, camera or microphone service from boot **[V]** | Boot only schedules ordinary jobs |
| Android 12+: no foreground service from the background **[V]** | Caught, continues as an ordinary job |
| Android 17: per-app memory limit **[V]** | Memory budget in section 7, exit reason read at start |

**Declarations.** Manifest: `RUN_USER_INITIATED_JOBS`, and the `dataSync` type on WorkManager's service. Because the service never runs on Android 14+, we may not need `FOREGROUND_SERVICE_DATA_SYNC` or its Play declaration **[U]**. Check the merged manifest and Play Console. If Play asks, declare it.

### 3.2 Background jobs

| Unique name | Kind | Does |
|---|---|---|
| `upload-drain` | One-time, needs network | Runs the upload engine |
| `upload-tap` | UIDT job (Android 14+) | Same, for a tap |
| `processing-check` | One-time, delayed | YouTube status for sent videos |
| `maintenance` | Every 12 h, network, battery not low | Re-queues due work, processing checks older than 6 h, deletions, 28-day refresh, pending revoke, old damaged files |

The number of scheduled jobs is fixed. We never schedule one job per video.

### 3.3 Startup recovery

Runs on every process start, once, in this order. Each step has a 10-second limit, and one failing step does not stop the rest.

1. `CallSilencer.recoverIfStale()`, because a silent phone is the most harmful leftover
2. Open the database. If corrupt, rebuild from the vault.
3. Rows in `RECORDING` without a live recording: inspect the file. **"Unknown" keeps it.**
4. Files without a row become videos on this phone, not sent by themselves
5. Jobs in `PREFLIGHT` or `UPLOADING` without a running engine: `WAITING`, keep the session
6. Jobs with `final_chunk_sent` and no video ID: ask the session, then `RECONCILING`
7. Rows in `DELETE_DUE`: get a new permit. Without one, back to `PRESENT`.
8. Queue `upload-drain` if anything is runnable

The camera button works after step 3. The rest continues in the background.

### 3.4 Phone makers that stop apps

Xiaomi, Samsung, Oppo, Vivo, Huawei and others may stop background work or block restart after reboot.

- **Nothing depends on the background.** Opening the app always continues everything.
- **Detect:** at start, compare the last `maintenance` run with now. If it is more than 36 hours late while work was waiting, count it. Also read `ApplicationExitInfo` (Android 11+).
- **Help, once per week at most:** "Your phone stopped Camcorder in the background. Keep the app open while videos upload." With a link to Android's battery page for the app.
- **We do not ask for the battery-optimisation exemption.** Play restricts it, and a tapped upload does not need it.
- **Force stop:** Android runs nothing until the user opens the app. Videos are safe. We state this in Help.

**Tests:** `am kill`, `am force-stop`, `am set-standby-bucket rare` and `restricted`, Doze (`dumpsys deviceidle force-idle`), reboot at each upload state, Task Manager Stop, on Pixel 8 Pro (Android 17) and Xiaomi (Android 16), then Samsung and Android 8.

## 4. Offline

| Action | Offline |
|---|---|
| Record, review, gallery, play, delete, settings, FAQ, test recording | Works |
| Upload | Waits, with "Waiting for internet". Starts by itself. |
| Sign-in, channel and verification guides | Clear message and Retry. The setup position is kept. |
| Sign out | Local data goes at once. The revoke follows later. |
| Deleting the phone copy | Does not happen. A fresh check is required. |
| Support and feedback | Draft kept, sent only when the user taps again |

- "Connected" is not "online". Login pages of hotels and planes give odd replies: anything that is not a valid Google JSON reply counts as `NETWORK`, never as an error of the job.
- When the network changes from Wi-Fi to mobile in the middle of a chunk and mobile data is off, the call is cancelled at once.
- 48 hours of waiting: one gentle notice. Never an endless spinner.

## 5. Number and type safety

| Danger | Rule | Test |
|---|---|---|
| Files over 2 GB or 4 GB | `ByteCount(Long)` everywhere. `Int` is not allowed for sizes (lint). `setFixedLengthStreamingMode` style calls use `long`. | 0, 1, 2^31−1, 2^31, 2^32, 5 GB sparse file |
| Adding or multiplying sizes | `Math.addExact`, `multiplyExact`. For **estimates**, an overflow becomes "very large", so we refuse to start rather than run out. | Boundary tests |
| Dividing by zero or by an unknown bitrate | `estimateMinutesLeft` returns null and the line is hidden | bitrate 0, negative |
| Percent | `offset / total` in `Double`, clamped 0 to 100, total 0 gives 0 | total 0, offset above total |
| Clock changes | Timeouts use `ElapsedMs`, deletion uses `ServerMs`. `not_before_wall` further ahead than the longest wait for that reason (26 h) counts as due now. | Clock forward 1 year, back 1 year, time zone, summer time |
| YouTube sends 64-bit numbers as text | Typed parsers, and anything unreadable is `Unknown`, never 0 | Bad JSON set |
| ISO durations (`PT1H2M3S`) | Own parser, checked against a table | Days, zero, overflow, garbage |
| `Range: bytes=0-N` | Next offset is N+1, at most total, never below the last confirmed one unless YouTube says so | Missing, reversed, huge |
| New values from YouTube | Every enum has `UNKNOWN(raw)`. Unknown never leads to deletion or a retry loop. | Unknown status |
| Saved settings from a newer version | Unknown value becomes the safe default: private choice kept as "ask again", never public | Downgrade test |
| Title and description length | Characters for the title, UTF-8 **bytes** for the description. Never cut inside an emoji. | Emoji, Arabic, 5000 and 5001 bytes |

## 6. Edge cases by workflow

| Workflow | Cases that must work |
|---|---|
| Setup | Kill at every step. Back button. Permissions refused, or refused for good. Account without channel. Several channels. Untick a permission. No Google services. Offline. Split screen. |
| Recording | See RECORDING.md section 4. Also: 0-second recording, tap Stop in the first second, SD card irrelevant (never used), camera in use, front camera only, no microphone. |
| Review | Leave during the countdown. Edit at second 9. Rotate. Card for a video already uploading. |
| Upload | Every row in ARCHITECTURE 7.4. File missing or changed size: `FILE_DAMAGED`. Account removed from the phone. Quota gone. Two hosts at once. App updated in the middle. |
| Deletion | Video removed on YouTube within 24 h: keep the copy. Privacy changed there: fine. User presses "Keep on phone". Playing at that moment. Clock moved. |
| Sign out | Offline. During a chunk. During processing. Twice in a row. Same account back after 6 days and after 8. |
| Export | Not enough space, picker cancelled, target removed, name already used. Partial copies are removed. |
| Phone full | Before, during and after recording. Database writes may fail too: we keep 300 MB free for this. |

## 7. Efficiency budgets

| Item | Budget | How |
|---|---|---|
| Idle, nothing pending | No wake-ups except `maintenance` (2 a day). No service, no timer, no wake lock. | `maintenance` is cancelled when nothing is pending |
| Memory while uploading | Under 120 MB total | 64 KB streaming buffer, never a whole chunk in memory |
| Memory in the gallery | Under 200 MB with 1,000 videos | Paging, thumbnails at 320 px, small cache |
| CPU while uploading, screen off | Under 5% of one core, encryption aside | No hashing of whole files, no re-encoding |
| Progress | Database once per chunk, screen at most 2 times a second, notification at most once per 2 s | Conflated flow |
| Recording | No dropped frames caused by us | Uploads pause (`RECORDING_NOW`), no database writes per frame |
| App start | Under 1.5 s to a working Record button on the slowest test phone | Recovery after step 3 runs behind |

`isLowRamDevice()` starts with HD. Measured with Macrobenchmark, `dumpsys meminfo` and Battery Historian on the release build. These budgets are targets, not measurements.

## 8. Failure reports and flood limits

**Supervision.** Every long-lived coroutine runs in a named supervised scope: a crash in one does not stop the others, restarts have a budget (3 in 10 minutes, then stop and show Retry), and each failure is reported. Android restarts the hosts.

**Where reports go.** Handled failures and stalls go to Sentry through `FailureReporter`. **Slack is still missing** (known company gap). Until it exists, a Sentry alert e-mail is the stopgap: more than 10 users with the same stall kind in 24 hours, or any "wrong channel blocked", "duplicate found" or "delete refused by mismatch".

**Events not started by a user** need a second review, with the worst case written down:

| Event | Limit on the phone | Worst case per phone per day |
|---|---|---|
| `upload_finished`, `upload_failed` | Once per job and final state | About 6 (soft cap of 3 uploads, plus retries) |
| `upload_waiting` | Once per job **and** reason, at most 5 a day | 5 |
| `stall_broken` | Once per kind a day, 5 in total | 5 |
| Sentry handled errors | Once per fingerprint a day, 10 in total | 10 |
| Sentry crashes | SDK default, plus stop after 3 crashes in 10 minutes | about 10 |

At 10,000 active phones that is at most about 160,000 PostHog events and 200,000 Sentry events a day in a total outage. The Sentry figure is high, so the Sentry project also gets a server-side rate limit and spike protection. Counters live in Room, so a crash loop cannot reset them. After quota is raised, repeat this calculation with the new upload cap.

Also needed: a review by a second person or model before the first release, as the conventions require. **Not done yet.**
