# Design review, 2026-12-23

> **History.** Section numbers refer to the 2026-12-23 version of ARCHITECTURE.md. The design was rewritten on 2026-12-24.

Paper review of `ARCHITECTURE.md` (A), `LOCALIZATION-AND-VOICE.md` (V) and `mockups.html` (M). No code exists, so nothing was run on a phone or against the real API. M was being restyled during the review, so **its issues are listed, not fixed**.

## Fixed in the .md files

| # | Severity | Finding | Fix |
|---|---|---|---|
| 1 | BLOCKER | Duplicate upload: sign out while YouTube is processing, sign in again, and the fully sent job went back to the queue | A 7.1, 9: a fully sent job can never re-queue or open a new session. It reconciles or asks. |
| 2 | HIGH | Duplicate upload: "Send with the YouTube app" left our own job waiting for the quota reset | A 8: job parked as `SENT_ELSEWHERE` first, then "Did it upload?" |
| 3 | HIGH | Auto-upload relied on a foreground service that Android 12+ refuses to start once the user has left the app | A 7.5: ordinary job in that case, exception always caught |
| 4 | HIGH | Tapping Cancel ended the prompt, and the design did not say that this must not start recording. A stuck voice could also block recording forever. | A 5.2: only a completed or failed prompt continues, 8 s limit |
| 5 | HIGH | After a 10 s Finalize delay, recovery could inspect or remove a file still being written | A 5.2: keep waiting, touch nothing, block a new recording |
| 6 | HIGH | V used `MediaActionSound` for the start sound. It is asynchronous with no end signal, so it could land in the video. | A 5.2, V 3 and 6: generated `AudioTrack` tones only |
| 7 | HIGH | Editing the review card raced with the 10 s auto-upload | A 6: compare-and-set hold. If the upload won, fields lock. |
| 8 | HIGH | Made for Kids had no answer if the user left before the card | A 2, 15: asked in setup, shown on each card |
| 9 | HIGH | Token calls did not name the account, so Play services could use its default one. (The channel check would still have stopped the upload.) | A 9: `setAccount` on every call |
| 10 | HIGH | Account binding, derived from Google data, was kept with no end date after sign-out. YouTube requires deletion within 7 days. | A 9: erased at 7 days, then the user picks the account |
| 11 | HIGH | Legal notice had no exact text and missed Retry and "Upload to this account instead" | A 2: text from API Terms 9.1, all upload screens |
| 12 | HIGH | A and V disagreed: interface name, cue list (5 setup screens had no spoken text), 300 ms against 2 s, countdown timing | A 4, V 3 and 6: one interface, full mapping, five new phrases |
| 13 | MEDIUM | V said unverified projects are locked to private. That ended on 2026-11-02. | V 3 corrected |
| 14 | MEDIUM | Voice manifest used ECDSA alone, below the company standard | V 5: hybrid ML-DSA-65 + ECDSA P-256, spare key |
| 15 | MEDIUM | Stop during "Starting…", or a start that never produces video, was undefined | A 5.1: Stop honoured, 5 s limit |
| 16 | MEDIUM | Cancel after the last byte, a video missing on YouTube at delete time, and a shared file deleted too early | A 7.1, 10 |
| 17 | MEDIUM | Android 13+ notification permission missing. Analytics could start before privacy consent. | A 7.5, 15 |
| 18 | MEDIUM | Videos recorded while signed out might have gone up by themselves after sign-in | A 6: ask once |

I also changed two product defaults to the safer choice: Wi-Fi only (A allowed 200 MB on mobile data, M said Wi-Fi only) and usage statistics off until the user says yes.

## To fix in mockups.html

| Severity | Issue |
|---|---|
| BLOCKER | The upload notice is missing on the screen after recording. Add it with its link directly above **Upload**, and on every other screen with an upload button. |
| BLOCKER | That screen has no description and no visibility choice. YouTube requires title, description and privacy. |
| HIGH | Missing setup screens: privacy and terms, camera and microphone, made for kids, auto-upload with the notice, test recording. Setup is "three questions"; the design has more. |
| HIGH | "No" is preselected for Made for Kids. It should show the setup answer, or nothing. |
| HIGH | Private and Keep are preselected. The design preselects nothing and marks Unlisted as recommended. Next stays disabled until a choice. |
| HIGH | The delete question lacks "We can't bring the original back from YouTube." |
| HIGH | Contact Support is a native form that "is saved and sent later". The design opens the mecres.com support page in a locked WebView, with message, retry and address when offline. |
| HIGH | Demo: `record()` calls `beep(990)` after recording starts, which breaks the main audio rule. Move it before `record()`. |
| HIGH | Missing states: auto-upload 10 s with Wait, low space, "Saving…", rescued video, damaged video, record without sound, over 15 minutes, app-wide quota with "Send with the YouTube app" and "Did it upload?", "Sent, not confirmed", "Upload again?", "Recorded for another account". |
| HIGH | Missing confirmations: delete the only copy, sign out with pending videos, Public. |
| MEDIUM | "Waiting for Wi-Fi" shows before Upload is tapped. "Failed" gives no reason. |
| MEDIUM | Share should ask "link or file", with a warning for private videos. |
| MEDIUM | Settings lack auto-upload, quality, terms and the Google permissions link. |
| MEDIUM | "YouTube will take more later" is wrong when our own quota ran out. |
| MEDIUM | Language list has Dutch where V has Cantonese. Screen texts differ from V's spoken phrases. |

## Left for the owner

1. **Quota is still the launch blocker:** 100 uploads a day for all users together. The audit must pass before public launch (O1).
2. Auto-upload after a 10 s countdown (O2) is our reading of "prior specific and express consent". Only Google's audit can confirm it.
3. Visibility (O5): A recommends Unlisted, M chose Private. Pick one.
4. Analytics and crash reports: one switch (A, O8) or two (M)? Confirm "off until yes", which means less data.
5. Confirm Wi-Fi only as the default.
6. Lawyer or native check of the notice, consent and deletion texts in 35 languages, and a voice for Hausa.
7. App name must not contain "YouTube", "YT" or a variant (brand rules).

## Checked, and not checked

**Confirmed in official docs today:** 100 uploads a day and midnight Pacific reset, public as default privacy, end of the private lock, notice text, Made for Kids duty, 7 and 30 day deletion, one project per client, naming rule, resumable upload rules, UIDT and foreground service limits, CameraX file validity by error, `MediaActionSound` behaviour.

**Not re-checked:** `hasFragileUserData`, CameraX 1.7.0 crash safety, backup exclusions, `longUploadsStatus`, OAuth verification time and 100-user cap, voice licences and prices. All **[LIVE]** items in A still need the spikes in 18.3, above all: file playable after a kill, background tokens for accounts with several channels, and recognising an upload by file name.
