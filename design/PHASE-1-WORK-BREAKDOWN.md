# Phase 1 work breakdown

Part of [ARCHITECTURE.md](ARCHITECTURE.md). English only: record, upload, gallery, setup, help.

**Who**
- **P**: pure logic, no Android, no I/O. An offline model (Qwen) may write the first draft from the contract and tests below. Sonnet reads, fixes and runs it.
- **S**: Sonnet writes it, normal review.
- **R**: Sonnet writes it, then line-by-line review by Opus. Used where a mistake loses a video, sends it to the wrong place, leaks something, or hangs.

**Done means:** acceptance tests pass, the file has its purpose comment and is under 300 lines, detekt and ktlint are clean, no text in code, and no new permission. Tests for P units are written **before** the draft and given to the model.

**Order:** W0 spikes → W1 → W2 → W3 and W4 in parallel → W5 → W6 → W7 → W8. Screens (W7) start only after the owner approves the demo changes (ARCHITECTURE section 17).

## W0. Ground work

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| G1 | Gradle project, version catalogue, module skeleton | `compileSdk`/`targetSdk` 36, `minSdk` 26, R8 on for release | Clean clone builds without keys. Release without keys fails. | S |
| G2 | CI: tests, detekt, ktlint, gitleaks, dependency check, Dependabot | GitHub workflow, no secrets for forks | A planted fake token fails the build | S |
| G3 | Build rules: module direction, `MediaStore` only in export, no `Int` sizes, no lock across suspend I/O | Custom checks | Each has a failing sample | S |
| G4 | Copy `:designsystem`, remove tokens, brand colours | `FeedbackSurveyClient(config: SurveyConfig)` | gitleaks clean, its own tests pass at SDK 36, source commit recorded | **R** |
| G5 | Spikes S1, S3, S4, S5, S10, then the rest | Throwaway app on both phones, results written in VERIFICATION.md | Every result has phone, version and date | **R** |

## W1. `:domain` pure logic

| ID | Unit | Contract | Acceptance (examples) | Who |
|---|---|---|---|---|
| P1 | `Units.kt` | `ByteCount`, `DurationMs`, `WallMs`, `ServerMs`, `ElapsedMs`; `ByteCount.plusOrNull(b): ByteCount?` | Negative refused. `Long.MAX + 1` gives null. | P |
| P2 | `ByteFormat.kt` | `formatBytes(b: ByteCount): SizeText(value, unit)` | 0, 999, 1_000_000, 5 GB. No rounding to "1000 MB". | P |
| P3 | `SpaceEstimator.kt` | `minutesLeft(free: ByteCount, bitsPerSec: Long, reserve: ByteCount): Long?`; `canStart(...)`: `Ok`, `TryLower(Quality)`, `Full` | bitrate 0 gives null. Free below reserve gives 0. 4K needs 3 minutes plus reserve. | P |
| P4 | `IsoDuration.kt` | `parseIsoDuration(s: String): DurationMs?` | `PT15M`=900000, `P1DT1S`, `PT0S`, garbage and overflow give null | P |
| P5 | `RangeHeader.kt` | `nextOffset(header: String?, total: ByteCount): OffsetResult` | null gives 0. `bytes=0-99` gives 100. Reversed or above total gives `Invalid`. | P |
| P6 | `ChunkPlanner.kt` | `nextRange(offset, total, chunk): ByteRange?`; `isFinal(range, total)` | 0-byte file refused. Exact multiple. 5 GB. Offset = total gives null. | P |
| P7 | `Backoff.kt` | `delay(attempt: Int, retryAfterSec: Long?, rnd: Random): DurationMs` | 5 s to 1 h, jitter ±20%, `Retry-After` wins, capped at 24 h, attempt 1000 does not overflow | P |
| P8 | `QuotaClock.kt` | `nextReset(nowUtc: Instant): Instant` (midnight Los Angeles) | Both clock-change days, 23:59 and 00:00 | P |
| P9 | `MetadataRules.kt` | `checkTitle(s)`, `checkDescription(s)`: `Ok` or list of problems; `clip(s, maxBytes)` | 100/101 characters, 5000/5001 bytes, `<`, emoji not cut in half | P |
| P10 | `RegionPolicy.kt` | `reportsDefault(sim: String?, net: String?, locale: String?): ReportsRule` | GB+US gives strict. All null gives strict. US only gives on. Case ignored. All 30 EEA countries. | P |
| P11 | `ProgressMath.kt` | `percent(done, total): Int` | total 0 gives 0, clamp, 5 GB | P |
| P12 | `TapGuard.kt` | `accept(now: ElapsedMs): Boolean` | 599 ms no, 600 ms yes | P |
| P13 | `RecordingMachine.kt` | `reduce(state, event): Transition(state, effects)` | Every state and event pair from RECORDING.md section 1. Late countdown number ignored. First stop reason stays. | **R** |
| P14 | `UploadMachine.kt` | `reduce(job, event): Transition` | Every pair. No path from `final_chunk_sent` back to `QUEUED`. | **R** |
| P15 | `DeletionPolicy.kt` | `evaluate(facts: DeletionFacts): DeletionDecision` (`Permit`, `NotYet(at)`, `Refuse(why)`) | Full truth table. 23:59:59 gives `NotYet`. Unknown status gives `Refuse`. | **R** |
| P16 | `ErrorMapper.kt` | `map(http: Int, reason: String?, step: Step): Failure` | Every row of ARCHITECTURE 7.4, unknown gives `Unknown` | P, then **R** |
| P17 | `QualityPicker.kt` | `pick(wanted, available): Picked(option, stepped: Boolean)` | 4K to Full HD to HD, shape kept, empty list handled | P |
| P18 | `StopLimits.kt` | `limits(free, quality): Limits(maxBytes, warnAt)` | Leaves 300 MB. Never negative. | P |
| P19 | `GalleryStatus.kt` | `statusOf(video, job?): StatusText` | Every job state and copy state has exactly one text and one action | P |
| P20 | `SetupFlow.kt` | `next(step, facts): Step`, `count(flags)` | 7 steps in phase 1, no channel loops, skip verification | P |
| P21 | `StoppedDetector.kt` | `shouldShow(failures, notice, now): Boolean` | Three **different** jobs over 1 h. Expired notice ignored. | P |
| P22 | `RemoteNoticeParser.kt` | `parse(bytes): Notice?` | Unknown code, over 4 KB, expiry over 7 days, bad JSON: all null | P |
| P23 | Interfaces and sealed types from ARCHITECTURE section 4 | As written there | Compiles, every `when` exhaustive | S |

## W2. `:core:reliability` and `:data:store`

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| R1 | `StallMonitor` | `watch(op, block)` | No timer when idle. Cancels at the limit. A block that ignores cancel is shut out by epoch. | **R** |
| R2 | `SupervisedScope`, `RestartBudget` | `launch(name) {}`; `allow(key, now): Boolean` | One crash leaves others running. Fourth restart refused. | **R** (budget: P) |
| R3 | `OrderedLock` | `withLock(level) {}` | Wrong order throws in debug | **R** |
| R4 | `FailureReporter`, `OncePer` counters | `report(kind)`; at most N a day, stored in Room | 1,000 reports send at most the cap, also after restart | S |
| D1 | Room entities, DAOs, callback index | Tables from ARCHITECTURE section 13 | Second live job for a video refused. Negative size refused. | **R** |
| D2 | `VideoRepository`, `UploadJobRepository` | `transition(id, from, version, epoch, change): Boolean` | Two writers: one wins, the other gets false | **R** |
| D3 | `FileVideoVault`, `LeaseTable` | `VideoVault` | Delete waits for leases. Only UUID names accepted. Missing file is not an error. | **R** |
| D4 | `FileHealthInspector` | `inspect(file): FileHealth` | Good, cut off, empty, not a video, reader hangs (limit gives `Unknown`) | S |
| D5 | `DatabaseRebuilder` | `rebuild(vault): Int` | Corrupt file set aside, all videos listed, nothing deleted | **R** |
| D6 | `SettingsStore` | Typed DataStore | Unknown value gives the safe default | S |
| D7 | `SecretBox`, `DeviceSecret` | `seal(plain, rowId): ByteArray`, `open(...)`: value or `KeyLost` | Wrong row fails. Changed byte fails. Lost key handled. Version byte present. | **R** |
| D8 | `StartupRecovery` | `run(): RecoveryReport` | Order in RELIABILITY 3.3. One failing step does not stop others. Running twice changes nothing. | **R** |

## W3. Recording

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| C1 | `ToneSynth` | `tone(hz, ms, rate): ShortArray` | Length, no clipping, fade in and out | P |
| C2 | `TonePlayer` | `playToEnd(samples)` | Returns after the last sample left. Cancel works. | S |
| C3 | `PhoneVoicePrompts` | `VoicePrompts` with the phone's voice, tones as fallback | Missing or slow voice gives tones in 300 ms | S |
| C4 | `CameraSession` | Bind, unbind, options | Rebind after rotation and quality change, both phones | S |
| C5 | `CameraXCapabilities` | `CaptureCapabilities` | Every offered option records | S |
| C6 | `CameraXRecorder` | `start(spec, listener)`, `stop()` | Fake and real: start, stop, finalize errors, size limit | **R** |
| C7 | `DefaultRecordingController` | `RecordingController`, uses P13 | Stop never lost with a full channel. Countdown cancel never records. | **R** |
| C8 | `InterruptMonitors` (calls, battery, storage, heat, lifecycle) | One small file each, emit `StopReason` | Each fires once | S |
| C9 | `ZenRuleSilencer` (10+), `LegacySilencer` (8, 9), `SilenceMarker`, `SilenceWatchdog` | `CallSilencer` | RECORDING.md section 7, with kills at each step | **R** |
| C10 | `ThumbnailMaker` | `make(id): ThumbName?` | 320 px, 5 s limit, failure is harmless | S |

## W4. YouTube access

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| Y1 | `YouTubeJson` models and parsers | `parseChannels`, `parseVideos`, `parseError` | 64-bit numbers as text, unknown values, missing fields, login-page HTML | P, then S |
| Y2 | `HttpClientFactory` | OkHttp: HTTPS only, limits, no body logging | Redirect to another host never carries the token | **R** |
| Y3 | `GoogleAuthorizer` | `authorize(host)`, `token(account)`, `clear`, `revoke` | Always names the account. 401 clears once. | **R** |
| Y4 | `YouTubeRestClient` | `myChannels`, `videoStatus`, `recentUploads` | 50 ids per call. `Date` header returned. | S |
| Y5 | `ResumableUploadClient` | `openSession`, `sessionOffset`, `sendChunk` | Request cannot be built without privacy. All fake-server cases. Host allow-list. | **R** |
| Y6 | `FileChunkBody` | OkHttp body from a file range, 64 KB buffer, heartbeat | Memory flat for 5 GB. File shrinks: clean error. | **R** |
| Y7 | `BindingKey` | `of(sub, channelId, secret): AccountBinding` | Same input same key. Different channel different key. | **R** |
| Y8 | `DefaultAccountManager` | `AccountManager` | W6, W7, W14, W15, W30 | **R** |

## W5. Upload

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| U1 | `UploadEngine` | `drain(stop: StopSignal): DrainResult` | W3, W27, W31 | **R** |
| U2 | `UploadRun` | One job from claim to PROCESSING | W4, W5, W28, W29. Kill between every pair of steps. | **R** |
| U3 | `Reconciler` | `resolve(job): Adopt, Ask, Wait` | One match, none, two matches (asks) | **R** |
| U4 | `ProcessingChecker` | `check(jobs)` | Times in 7.2, 50 per call | S |
| U5 | `DefaultUploadQueue` | `UploadQueue` | Hold against the engine, cancel before and after the last chunk | **R** |
| U6 | `UploadScheduler` | `schedule(trigger)` picks the host | Table in 7.5 on Android 8, 13, 14, 16. Refused start falls back. | **R** |
| U7 | `UploadWorker`, `UploadJobService` | Thin: start, stop, notification | Stop ends the call within 2 s | S |
| U8 | `MaintenanceWorker` | Fixed list of small tasks | One failing task does not stop others. Not scheduled when idle. | S |
| U9 | `PhoneCopyRemover` | Permit, delete, `freed_bytes` | W1, W25, W26, kill in the middle | **R** |
| U10 | `UploadNotifications` | Progress, Pause, Cancel, needs-you, Finish now | No title on the lock screen. At most one update per 2 s. | S |
| U11 | `ConstraintsPolicy` | `mayRun(job, net, battery, recording): Boolean or Reason` | Mobile data off, 14% and charging, recording now | P |
| U12 | `VideoExporter` | MediaStore on 10+, file picker on all | Pending flag, partial copy removed, no space | S |

## W6. Telemetry and support

| ID | Unit | Contract | Acceptance | Who |
|---|---|---|---|---|
| T1 | `AppEvent`, `AppError` | Sealed, only enums, buckets and counts | A free-text property cannot be written | S |
| T2 | `ReportsSwitch` | `state`, `set(on)` | W35, W36. Nothing before Accept, checked with a proxy. | **R** |
| T3 | `PostHogSink`, `SentrySink` | Behind `Telemetry` | Scrubber removes paths, addresses, titles from crash texts | **R** |
| T4 | `SupportWiring` | Copied controllers with our product name and versions | Feedback carries app version, OS version and locale. Draft survives offline. | S |

## W7. Screens (after demo approval)

Every screen has a preview and a layout test for all sizes, with its primary button visible.

| ID | Unit | Acceptance | Who |
|---|---|---|---|
| X1 | `AppGraph`, navigation, theme, display size | No account sends every route to sign-in | S |
| X2 | Setup: one file per step, plus channel and verification guides | Kill at each step returns there | S |
| X3 | Home: ready line, banners, Record | Works offline and with an expired sign-in | S |
| X4 | Camera, countdown, recording, saving | RECORDING.md sections 1 and 6 | **R** |
| X5 | Review card with countdown | Edit at second 9. Public asks twice. Notice visible. | **R** |
| X6 | Gallery, status, Keep on phone, delete dialogs | Every status from P19 | S |
| X7 | Player, share | Read permission granted, lease held | S |
| X8 | Settings | Each row saves and survives a restart | S |
| X9 | Before you uninstall, manage space | Count is right with 0, 1 and 3 | S |
| X10 | Help, FAQ, tickets, feedback | Offline draft | S |
| X11 | Problem screens: full, camera off, no sound, uploads stopped, signed out, rescued | Each has one working button | S |

## W8. Finish

| ID | Unit | Acceptance | Who |
|---|---|---|---|
| F1 | Property tests over the fake YouTube | 10,000 random runs, the three "always true" rules hold | **R** |
| F2 | Phone test pass on all test phones | All **phone** walk-throughs, results dated | S, owner's phones |
| F3 | Efficiency measurements | Budgets in RELIABILITY section 7, real numbers written down | S |
| F4 | Security pass | SECURITY section 6 | **R** |
| F5 | Release build from the bundle, closed testing | W1 to W4 on the signed build | S |

**Good offline jobs:** P1 to P12, P17 to P22, C1, U11 and the restart budget. About 21 small units, each one file with tests given. **Never offline:** anything marked R except the first draft of P16.
