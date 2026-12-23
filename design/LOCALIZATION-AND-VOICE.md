# Localization and voice audio plan (design only, 2026-12-23; no audio generated)

> **2026-12-24: this is phase 4.** The cue and phrase list below predates the nine-step setup, and support is now native instead of a web page. Redo both before starting. See PHASES-2-TO-4.md section 6.

## 1. What Battery Doctor actually used

**Evidence**
- `WhiteBear/docs/DEV_RELEASE_NOTES.md:92` says `voice_fast_charging.ogg` is Kokoro `af_heart`.
- `~/kokoro/gen2.py` / `gen3.py` use `kokoro_onnx` + `kokoro-v1.0.onnx`, voice `af_heart`, speed 0.95, `en-us`, with the phrases "Phone is getting warm.", "Charging.", "Charging stopped.".
- Seven `res/raw/voice_*.ogg` clips are Opus, 2.8-6.9 KB each. `VoiceClip.kt` says they are English only.

**Inference**
- The clips from commit `b8f28149` (low battery, charged, fully charged) also came from Kokoro `af_heart`: `gen.py` (same morning) produced candidates for them in af_heart, af_bella and am_michael. No file records the final choice.
- The WAV-to-Opus conversion step was not found.
- `piper-voices` holds only `en_US-lessac-high`; nothing shows it was used, and the Lessac dataset is research-only, so do not use it.

**Decision:** same model and voice (Kokoro-82M v1.0, `af_heart` for English). Model licence is Apache-2.0.

## 2. Languages and voice source

"Top 35" is a judgement call by total speakers and app reach (rankings differ by source). K = Kokoro (build time). A = Azure neural TTS, paid S0 (build time). P = a Piper voice on the commercial-use list also exists.

| # | BCP-47 | Language | RTL | Audio | Note |
|--|--|--|--|--|--|
|1|en-US|English||K|af_heart, grade A|
|2|zh-Hans-CN|Mandarin||K|Kokoro zh voices graded D; A if reviewer rejects|
|3|hi-IN|Hindi||K|grade C|
|4|es-ES|Spanish||K||
|5|ar|Arabic|yes|A|P (ar_JO)|
|6|fr-FR|French||K|one voice, B-|
|7|bn-BD|Bengali||A|P (SA)|
|8|pt-BR|Portuguese||K||
|9|ru-RU|Russian||A|P|
|10|ur-PK|Urdu|yes|A||
|11|id-ID|Indonesian||A|resource folder may need `values-in`|
|12|de-DE|German||A|P|
|13|ja-JP|Japanese||K|grade C+; use misaki[ja] G2P|
|14|mr-IN|Marathi||A|P (SA)|
|15|te-IN|Telugu||A|P (SA)|
|16|tr-TR|Turkish||A||
|17|ta-IN|Tamil||A|P (SA)|
|18|yue-Hant-HK|Cantonese||A|use zh-HK voices|
|19|vi-VN|Vietnamese||A|P|
|20|fil-PH|Filipino||A||
|21|ko-KR|Korean||A||
|22|fa-IR|Persian|yes|A||
|23|ha-NG|Hausa||**gap**|see below|
|24|sw-KE|Swahili||A||
|25|jv-ID|Javanese||A||
|26|it-IT|Italian||K|grade C|
|27|pa-Guru-IN|Punjabi (Gurmukhi)||A|Shahmukhi (RTL) not included|
|28|gu-IN|Gujarati||A|P (SA)|
|29|th-TH|Thai||A||
|30|kn-IN|Kannada||A|P (SA)|
|31|am-ET|Amharic||A||
|32|ml-IN|Malayalam||A|P (SA)|
|33|pl-PL|Polish||A|P|
|34|uk-UA|Ukrainian||A|P|
|35|ms-MY|Malay||A||

**Coverage:** Kokoro 8 of 35 (en, zh, hi, es, fr, pt-BR, ja, it). Azure fills 26. **Hausa** is in neither, and no permitted Piper voice was found. Options: (a) test Google Gemini TTS for Hausa (support not confirmed); (b) pay a native speaker to record about 10 lines (recommended if (a) fails). Meta MMS is non-commercial, so excluded.
Battery Doctor also ships Pashto (`ps-AF`, RTL; Azure has it). Add it as a 36th if you want parity across apps.

**Alternatives and licences**
- **Piper:** licence is per voice. Use only voices and qualities on [COMMERCIAL_USE.md](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md), keep each MODEL_CARD, add credits. SA = CC BY-SA; whether share-alike reaches generated audio needs legal advice. It would cover 13 of the gaps for free, but none of ur, id, tr, ko, fa, th, sw, pa.
- **Azure:** output use rights for prebuilt voices are tied to the paid tier, not free F0 ([Product Terms](https://www.microsoft.com/licensing/terms/en-US/product/MicrosoftAzure/all); re-read before generating). Say in About that voices are synthetic. Text volume is about 35k characters, so cost should be under USD 2.
- **Google Cloud / Gemini TTS:** possible second source; output terms not verified here.
- **Android TextToSpeech:** no files and no licence cost, but voices depend on the phone's engine and downloads. Offline availability per language was not verifiable. Use as fallback only.

## 3. Spoken phrases

| ID | English source |
|--|--|
|`onb_1`|"Record a video, and it goes to your YouTube channel."|
|`onb_2`|"Big buttons. You always know when you are recording."|
|`onb_3`|"Your videos stay out of the phone's main gallery."|
|`login_help`|"Sign in with your Google account. We never see your password."|
|`visibility_help`|"Choose who can watch. Unlisted: anyone with the link. Private: only you. Public: everyone."|
|`delete_help`|"After a successful upload, should we delete the copy on this phone? If you say no, it stays here. We can't bring the original back from YouTube."|
|`privacy_help`|"Please read how we handle your data, then tap Accept to go on."|
|`permissions_help`|"We need the camera and the microphone to record your videos."|
|`auto_upload_help`|"Should we upload each new video for you? If you say no, you tap Upload each time."|
|`kids_help`|"Are your videos made for children to watch? Filming your children does not by itself mean yes."|
|`test_help`|"Try a short test. This one is never uploaded."|
|`rec_intro`, `n3`, `n2`, `n1`|"Recording starting", "3", "2", "1"|
|`rec_stopped`|"Recording stopped"|

Privacy and upload claims above must match the final product and legal review. Since 2 November 2026 YouTube no longer locks uploads from unverified projects to private ([revision history](https://developers.google.com/youtube/v3/revision_history)), so all three choices can be offered. A channel's own settings can still force private.

**Cue mapping** (`Cue` in ARCHITECTURE.md section 4): SLIDE_1..3 = `onb_1..3`; SETUP_PRIVACY = `privacy_help`; SETUP_PERMISSIONS = `permissions_help`; SETUP_SIGN_IN = `login_help`; SETUP_VISIBILITY = `visibility_help`; SETUP_MADE_FOR_KIDS = `kids_help`; SETUP_AUTO_UPLOAD = `auto_upload_help`; SETUP_DELETE_LOCAL = `delete_help`; SETUP_TEST = `test_help`; RECORDING_COUNTDOWN = `rec_intro`+`n3`+`n2`+`n1`; RECORDING_STOPPED = `rec_stopped`.

**Rules**
- Recording starts only after the last countdown clip has left the speaker, plus the guard gap (ARCHITECTURE.md 5.2), so speech is not in the video. Target timing: `rec_intro` about 1.2 s, then one number per second; the whole countdown must stay under 6 s in every language (the app gives up at 8 s). Play "stopped" only after the recorder has finalized.
- Never announce "stopped" or "started" unless the recorder state confirms it. A failure gets its own visual error and vibration.
- Separate countdown clips keep the on-screen numbers in step. Stop, back or an incoming call cancels the countdown.
- Speaker button: tap to play, tap to stop; stop on screen change; respect audio focus. Do not double-speak when TalkBack is on.
- Voice setting off: use tones generated in code and played through `AudioTrack` (no packaged files). Not `MediaActionSound`: it plays asynchronously with no end signal, so the start sound could be recorded. Keep the blinking dot, timer and vibration in all modes, since volume may be zero.

## 4. Translation and review workflow

1. `values/strings.xml` (UI) and `voice_script.json` (spoken text, written for the ear) are the sources. Each string has a context note and length limit; a shared glossary fixes "upload", "private", "unlisted", "delete".
2. Machine first draft with a strong multilingual model. Battery Doctor's Qwen 14B drafts had broken XML and dropped placeholders, and were marked "needs native review".
3. CI gate: XML valid, same keys, same placeholders and plurals, no empty strings, length limits. A failed file does not merge.
4. Second-model back-translation flags meaning drift.
5. Native review: **mandatory** for consent, delete, visibility, sign-in and privacy text; record reviewer and date per locale. An unreviewed locale is not offered in the picker.
6. Generate audio from approved text only. Store model, voice, speed, script hash and audio hash; regenerate only changed lines. A native listener approves each language.
7. Per-app language picker (`locales_config.xml`), RTL with start/end, system Noto fonts, test at 200% font size on 360 dp.
8. Credits screen and Play listing in the same locales.

## 5. Delivery without bundling

| Option | For | Against |
|--|--|--|
|Play Asset Delivery on-demand|Google hosting and integrity|Audio change needs an app release; Play-only; packs re-patched with updates; language selection is ours to manage|
|**CDN with signed manifest**|Fix audio any time; matches Battery Doctor's hosted alarm sounds (Cloudflare Pages)|We own signing, caching, retry|
|On-device TTS only|No files, works offline if installed|Uneven languages and quality; not the requested voice|

**Recommend:** CDN download of one language pack, with on-device TTS as fallback. PAD is the second choice.

**Size (estimate):** Opus mono about 24 kbps; about 45-75 s of speech per language = 150-300 KB; all 35 about 5-11 MB hosted. A user downloads one language.

**Protocol**
- `GET /voice/v1/manifest.json` + detached `manifest.sig`: hybrid **ML-DSA-65 + ECDSA P-256**, both must verify (company standard, section 2; ECDSA alone is only "acceptable while migrating"). The file names its algorithm and key id. Two public keys ship in the app, current and spare, so a key can be replaced; private keys stay offline, never on the host. Verify before parsing.
- Manifest: schema, monotonic `version` (reject lower, to stop rollback), per locale: file list with id, bytes, SHA-256. Caps: manifest 64 KB, file 500 KB.
- HTTPS only, no redirects, 10 s connect / 15 s read timeouts. Paths are built from allow-listed locale and id values, never from raw manifest text.
- Download to `filesDir/voice/.tmp`, check length and SHA-256, then atomic rename to `voice/<locale>/<version>/`. Switch the active version only when the whole pack verifies, so one announcement never mixes versions.
- One mutex per locale; WorkManager unique work; backoff with jitter. Delete old versions after the switch, never during playback. Keep in `filesDir` (not `cacheDir`) and exclude from backup.
- Re-hash before first use after an app update; a corrupt file is deleted and re-queued. Check the manifest at most daily.
- Start the download when the language is known (first launch, or picker change), without blocking onboarding.
- No user identifiers in requests.

## 6. Offline first run (no downloaded audio)

This is the implementation of `VoicePrompts` (ARCHITECTURE.md section 4). Choose once per cue, never per clip, so one countdown never mixes voices:
1. Verified downloaded clip.
2. On-device TTS for the app locale, only if `isLanguageAvailable` passes and the voice neither needs the network nor reports "not installed". Declare the `TTS_SERVICE` `<queries>` entry; handle init failure. The engine is started at app launch with a 2 s limit; if it is not ready when a cue is needed, skip to step 3, because `prepare()` may take at most 300 ms.
3. No voice: countdown uses generated `AudioTrack` tones (a beep per number, all before the microphone opens) + large numerals + vibration. The welcome speaker button shows large read-along text, a tone, and "Voice will download when you are online" with an "Install phone voice" action.

The countdown never waits for a download. Step 3 does not speak: with no files in the package, speech on a first run without network and without a phone voice is impossible. Likeliest affected (inference): Hausa, Javanese, Amharic, Punjabi, Persian. Do not fall back to English speech unless the user chose English.

## 7. Before build: open checks
- Test TTS availability for all 35 on real Android Go, Samsung and Xiaomi phones.
- Audition Kokoro non-English voices with native listeners (several have thin training data).
- Confirm the exact Azure voice per locale with the `voices/list` endpoint; re-read the terms.
- Resolve Hausa.

Sources: [Kokoro VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md), [Piper commercial list](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md), [Azure languages](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts), [Play Asset Delivery](https://developer.android.com/guide/playcore/asset-delivery).
