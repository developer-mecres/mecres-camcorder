# Phases 2 to 4

Part of [ARCHITECTURE.md](ARCHITECTURE.md). Marks: **[V]** official docs, **[LIVE]** prove first, **[U]** not verified. Each phase gets its own work breakdown when it starts.

**Prepared in phase 1:** the `video` table has a `source` column, `freed_bytes` and `counter` exist, and the upload engine reads through `ChunkSource`, so it does not care where a file came from.

## 1. Phase 2 overview

| Source | How the user picks | Permission | Do we copy the file? | Can we delete the original? |
|---|---|---|---|---|
| Videos on the phone | Android's video picker | None **[V]** | No. We keep read access with a persistable grant **[V]** (limit 5,000). | With Android's own confirmation, only while the app is open (11+) **[LIVE]** for picker addresses |
| Downloaded MP4 | System file picker, `ACTION_OPEN_DOCUMENT` | None **[V]** | No | Yes, if the provider says `FLAG_SUPPORTS_DELETE` **[V]** |
| Downloaded ZIP | Same | None | Videos are unpacked into our private folder | Same, after every video in it is done |
| Google Photos | Google's Photos Picker | Google scope `photospicker.mediaitems.readonly` **[V]** | Downloaded into our private folder | **Never.** Only the user can, in Google Photos. |

**Why not list all phone videos:** `READ_MEDIA_VIDEO` is limited by Play to apps that cannot do their job with the picker, and needs a declaration **[V]**. Ours can. This changes the demo (question Q2). The "On this phone" tab then shows recordings plus everything the user has picked.

**Why not read the Download folder:** Android 11+ does not let an app ask for that whole folder **[V]**. Picking single files in it is allowed.

## 2. Import pipeline

```
PICKED ─► CHECKING ─► (DOWNLOADING | UNPACKING) ─► READY ─► normal upload job
             └► NOT_A_VIDEO / TOO_BIG / NO_ACCESS     └► PAUSED(space | network) ─► continues
```

- One import at a time, saved in an `import_item` table with `batch_id`, so a kill continues where it stopped.
- A long copy or unpack runs in the same hosts as uploads (ARCHITECTURE 7.5).
- **Lost access** (file moved, deleted, grant dropped): "We can't open this video any more. Pick it again."
- **Duplicates:** same name, size and length as an earlier import asks "This looks like a video you already added. Add it again?" A full content check would read gigabytes, so we do not do it.
- **Bulk and quota:** at most 20 videos per pick, and imported videos wait behind new recordings. The screen says how many can go today.
- Google storage almost full: "Before you start" shows count, free space and "do not uninstall or delete meanwhile". Sizes are unknown before download, so we never invent them.

**The delete question** ("Delete after upload? Keep / Delete") is asked once per batch when uploading starts. The answer is stored on each job. The **same 24-hour rule** applies as for recordings (ARCHITECTURE section 10), so there is one rule to explain. A ZIP is deleted only when every video in it is confirmed for 24 hours. Skipped non-video files are named first: "This ZIP also has 2 photos". If any exist, the ZIP is kept unless the user says yes to that too. If Android refuses the deletion: "Please delete it in Files", with a button.

## 3. Google Photos Picker

1. Ask for the extra scope only when the user opens this feature.
2. Create a session and open its address in the browser or a Custom Tab. Whether it returns to the app smoothly is **[LIVE]**.
3. Poll as often as `pollingConfig` says, only while our screen is open, until its timeout.
4. List items, keep videos with status `READY`, delete the session.
5. Download with `=dv` and the token, one at a time, into `*.part`. Addresses live 60 minutes **[V]**, so fetch a new one from the item list when needed. Whether an interrupted download can continue with `Range` is **[U]**. If not, that file starts again.

It is a high-quality copy, **not the original** **[V]**, and the app says so. The app cannot list, sort by size, or delete anything in Google Photos **[V]**. Our "keep the app open" text stays, because downloads may be cut in the background.

The new scope needs its own Google verification. Submit it together with the YouTube scopes to avoid a second review, if Google accepts a feature not yet public **[U]**.

## 4. Phase 3: surveys and the space message

**One coordinator, `PromptCoordinator`, decides what may appear.** Rules, all required: app open on a calm screen, nothing recording or uploading, at most one prompt per finished upload, at most one per day, never on an error, never asked twice.

| Prompt | When |
|---|---|
| Space freed | First calm screen after a deletion. Not a survey, so it does not count, but never at the same time as one. |
| Ease survey: very easy, easy, difficult, very difficult, Skip | After the first confirmed upload |
| Happy or angry | After the third confirmed upload |
| Feedback form | After angry, or from Help. Category chips and text. |

- "Confirmed" means YouTube has processed it.
- Counters are raised by compare-and-set in Room **before** the dialog opens, so a crash never repeats a question.
- Sending follows the shared rules: submit sends one feedback and one rating response, close sends the rating only, never an email in a rating. App version, OS version and locale are always added.
- Not sent (offline): kept encrypted, tried again at the next three starts, then dropped.
- **PostHog surveys needed in project 413958:** feedback and rating (needed in phase 1 for Help), ease (phase 3). All of type `api`, so no secret and no relay.

## 5. Ratings: a real policy conflict (question Q1)

The current plan is: happy → Capterra, remember it, and a week later ask that user for a Play rating.

| Rule | Conflict |
|---|---|
| Google in-app review: no questions about opinion "before or while presenting the rating button or card" **[V]** | A week's gap is not clearly "before", but choosing who sees the card by an earlier opinion is the practice this rule targets. Risk: removal of reviews or a policy warning. |
| Capterra: do not select reviewers by expected sentiment (from our earlier check, page not re-read) | Sending only happy users is exactly that |
| Capterra lists business software | A consumer camera app may not be accepted at all **[U]** |

**Recommendation**
1. Keep happy/angry as **feedback only**.
2. Request the Play card for **everyone**, whatever they answered: at least 5 confirmed uploads, at least 7 days since the first one, right after a confirmed upload, at least 7 days after any smiley question, once. Nothing of ours before or around it.
3. Drop Capterra, or put one neutral link "Review us" in Help for everybody.

The Play card may simply not appear, and Android does not tell us **[V]**. So nothing in the app may depend on it.

## 6. Phase 4: languages and voice

[LOCALIZATION-AND-VOICE.md](LOCALIZATION-AND-VOICE.md) is the plan. Before it starts:
- Its cue and phrase list was written for an older setup. It must be redone for the nine steps in the demo.
- It assumes a WebView for support. Support is now native, so those texts are translated in the app.
- The YouTube notice, consent and deletion texts need a human check in each language.
- Azure Speech key (build machine only, never in the app) and the signing keys for the voice list are needed then.

**Phase 1 prepares for it:** no text in code, plurals through resources, start and end instead of left and right, dates and numbers from the locale, and one test run in a pseudo-language and one right to left.
