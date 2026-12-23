# Security

Part of [ARCHITECTURE.md](ARCHITECTURE.md). Marks: **[V]** official docs, **[LIVE]** prove first, **[U]** not verified.

The company rule asks for a two-part threat model. Part A is the outside attacker. Part B is normally "the monitored child". This product monitors nobody, so part B here is **someone with the unlocked phone in hand**, and the user harming themselves by mistake.

## 1. Part A: outside attackers

| Threat | Protection | Test |
|---|---|---|
| Token stolen from the phone | Tokens only in memory, never logged, never in a database. Play services holds the grant. No refresh token. | Search database, files and logs after an upload |
| Session address stolen (it lets the holder send data to that upload) | AES-256-GCM with a Keystore key, erased when finished, never logged | Same search |
| Another app reads videos | Private storage. `FileProvider` shares one file at a time, read only. | Manifest test: only the launcher and the DND rule screen are exported |
| Another app calls our screens or receivers | Exported parts ignore all input. All `PendingIntent`s are immutable and explicit. | Fuzz with random extras |
| Man in the middle | HTTPS only, cleartext off, no user-installed certificates in release. No pinning on Google hosts, because their certificates change. | Proxy test must fail |
| Hostile or broken replies | Strict parsing, size limits (1 MB per reply), unknown values never cause deletion | Bad reply set |
| Redirect to another host with the token attached | Session address must be `https://www.googleapis.com` or `https://youtube.googleapis.com`, otherwise refused **[LIVE]** for the exact host. Redirects are not followed with the token. | Fake server returns another host |
| Fake build using our client ID | Android clients are tied to package and signing certificate. The owner turns on Google's app ownership check. The client ID is not a secret. | Release checklist |
| Someone burns our shared quota | Per-device cap, quota alert, remote pause. A changed app can ignore the cap, so this is **only partly solved** without a backend. | Accepted risk |
| Tampered status file | Fixed codes, no text or addresses, expires within 7 days (ARCHITECTURE 8.2). Worst case: uploads wait and the user sees "Try again". | Parser tests |
| Hostile text in titles or file names | Length and character checks, JSON encoding, never used as a path | Unit tests |
| Harmful imported file or ZIP (phase 2) | Section 4 | Section 4 |
| Bad dependency | Version catalogue, dependency verification file, Dependabot, secret and dependency scans in CI, few libraries | CI |
| Keys leaked through the public repo | Section 5 | gitleaks on full history |

## 2. Part B: the person holding the phone, and mistakes

| Threat | Protection |
|---|---|
| Child or visitor makes a video public | Public needs a second confirmation. Visibility is shown on every review card. The setting is never changed silently. |
| Video goes to the wrong person's channel on a shared phone | Account name on Home and review card, job binding, channel check before any byte |
| Someone switches account to send old videos to their own channel | Old jobs stay paused and say "Recorded for another account". Moving one needs a confirmation that names the channel. |
| Secret recording of others | No background recording, screen always shows RECORDING, Android's own camera indicator stays |
| Someone deletes the only copy | Two-step dialog that says "This is the only copy" |
| Someone opens the gallery | Android's screen lock is the protection. An app lock can come later. **Not in v1, stated openly.** |
| Notifications show private titles on the lock screen | Notifications say "Your video", never the title |
| Phone stays silent after a crash and an urgent call is missed | Marker, 15-minute watchdog, boot and start recovery. Off by default. |
| Recent-apps picture shows a child | Accepted. Blocking it would also block the user's own screenshots for support. |

## 3. Cryptography

One small module. Every stored value starts with a version byte, so algorithms can change later.

| Use | Algorithm | Key | If the key is lost |
|---|---|---|---|
| Session address, account id, email | AES-256-GCM, random 96-bit nonce, row id as extra data | Keystore, not exportable, no backup | Sign in again. Unsent jobs start over, sent ones reconcile. |
| Account binding | HMAC-SHA-256 | 256-bit random secret, wrapped by the Keystore key | User picks the account for waiting videos |
| Voice list (phase 4) | ML-DSA-65 **and** ECDSA P-256, both must pass | Public keys in the app | Packs are refused, tones are used |
| Network | TLS 1.3 from the platform. We prefer hybrid `X25519MLKEM768` where both sides offer it. **Not claimed until measured [LIVE].** | | |

**No video depends on a key.** Video files rely on Android's file encryption and app isolation. A second layer could destroy the only copy if its key is lost.

**Exception to record:** the status file is not signed, because it can only pause uploads. If it ever carries text or addresses, it must be signed like the voice list.

**Zero-knowledge.** Videos, titles and YouTube identity never reach Mecres, so this is already true for them. Google must read a video to process it, so it cannot be true there. Support tickets and feedback are readable by us and PostHog. Encrypting them would break search and replies, so we collect little instead. Price of this position: we cannot restore a lost video or look up why one user's upload failed.

## 4. Imported files and ZIPs (phase 2)

1. **We never use a name from a ZIP as a path.** Each entry gets a new UUID name in one empty folder. This removes path traversal completely. The original name is kept only as cleaned display text.
2. **Read as a stream, one entry at a time.** Limits: 500 entries, 50 GB unpacked, 100:1 compression ratio per entry above 10 MB, 24 h. We count real bytes and ignore the size the ZIP claims.
3. **Space:** before and during every entry, 1 GB must stay free. Otherwise stop cleanly: "Paused: not enough space".
4. **Only videos.** First bytes must look like MP4, MOV, 3GP, WebM or MKV, **and** Android must find a video track with a length. Everything else is skipped and counted: "2 files were not videos".
5. No ZIP inside a ZIP, no encrypted entries, no links. Same name twice: both are kept under their own UUIDs.
6. Unpack to `*.part`, flush, then rename. After a crash, finished entries stay and only the unfinished one starts again.
7. Reading video headers uses Android's media code, which has had security bugs. It runs with a time limit, and a crash there marks the file as bad so it is not tried again.

Tests: path tricks (`../`, absolute, backslash, null byte), 42.zip style bombs, a lying size, cut-off archives, over 4 GB (ZIP64), 100,000 empty entries, odd text encodings, disk full in the middle, kill in the middle.

## 5. Keys in a public repository

`github.com/developer-mecres/mecres-camcorder` is public, including its history.

| Value | Local | CI | Secret? |
|---|---|---|---|
| `SENTRY_DSN` | `local.properties` | GitHub secret | Can only send events **[V]**, but anyone holding it can send junk. Kept out of Git. |
| `POSTHOG_PROJECT_TOKEN` and survey ids | `local.properties` | Secret | Same |
| PostHog host, project id, support address | Committed | Committed | No |
| Sentry upload token, PostHog personal keys, Play service account | Never in the app | Secret, release job only | **Yes** |
| Signing keystore and passwords | Outside the repo | Secret, protected environment | **Yes** |

- Gradle reads the environment, then `local.properties`, and writes `BuildConfig` in `:platform:telemetry` and the support wiring only. `local.properties.example` lists names with empty values.
- A debug or forked build without values works with telemetry and feedback off. A **release** build without them fails.
- **Honest limit:** these values can be extracted from a published APK. Use rate limits, and rotate on abuse.
- Forks get no secrets **[V]**. Never use `pull_request_target` to run fork code.
- Gitleaks before each commit and in CI, with rules for `phc_`, `phx_` and Sentry DSNs. GitHub push protection on. If one is committed: rotate first, then clean history.
- **Watch out:** `FeedbackSurveyClient.kt` in WhiteBear contains tokens. They must be removed while copying (unit G4 in the work breakdown).
- The licence file is AGPL-3.0. The copied WhiteBear code becomes public under it. The owner should confirm that is intended.

## 6. Before each public release

Threat model re-read, Semgrep, gitleaks, dependency scan, line-by-line review of all units marked **R**, an entry in the security review log, Play Data safety form, and a test on the signed release build.
