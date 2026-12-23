# Ideas and name

Checked 2026-12-23. **[V]** = confirmed on an official page listed at the end. **[J]** = our judgement or general knowledge, to be tested. Effort: S = days, M = 1-2 weeks, L = more than 2 weeks.

**Decided by the owner, 2026-12-23: the name is Mecres Camcorder** (MECRES above "Camcorder"). The name research below is kept for the record; "Camcorder" itself was not checked for conflicts. Best three extra features: a "Safe to delete" status, trouble warnings while recording, and one-tap sharing to chosen people.

## 1. Facts that shape the ideas

| Fact | What it means for us |
|---|---|
| All our users together get 100 uploads a day by default. More needs a compliance audit. **[V]** | The biggest launch risk. Avoid any idea that multiplies uploads, such as splitting videos. |
| Since 2026-11-02, uploads from unaudited projects are no longer forced to private. **[V]** | Unlisted and public work from day one. Older advice online is out of date. |
| If the app sends no privacy value, YouTube makes the video **public**. **[V]** | Always send the value, and show the one YouTube returns. |
| Unlisted: anyone with the link can watch and pass it on, no account needed. Private: only invited people. **[V]** | Unlisted suits grandparents. Say plainly that the link can be passed on. |
| Channels not verified with YouTube are limited to 15 minutes per video. **[V]** | Warn before minute 15, not after. |
| Automated uploads need the user's prior, specific, express consent. **[V]** | Setup needs a clear yes to auto-upload. |
| Child-directed apps may not upload to YouTube at all. **[V]** | Target adults only: no "kids mode", no childlike branding. |
| Files in app storage are removed when the app is uninstalled. **[V]** | Keeping videos out of Google Photos has a cost: uninstalling can lose videos not yet uploaded. |
| Planned permissions are `youtube.upload` and `youtube.readonly` (ARCHITECTURE.md, D7). | Ideas that edit videos or make playlists need a broader permission. Leave them for later. |

## 2. Ranked ideas

Ranked by how much real pain each removes for its effort. The core features already requested are not repeated here.

| # | Idea | Who | Problem it solves | Effort | Constraint | v1 |
|---|---|---|---|---|---|---|
| 1 | **"Safe to delete" status.** Each video shows one of three states, in words, icon and colour: "Only on this phone", "Sending", "Safe on YouTube". | All | "Did it upload? Can I delete it?" | S | Show "Safe" only after YouTube reports processing is finished, not when the upload ends. | **Yes** |
| 2 | **Trouble warnings while recording.** Spoken and on screen: silent microphone, low storage, low battery. | All, seniors most | Finding out later that the school play has no sound or stopped halfway | M | CameraX reports sound level and microphone state **[V]**. Spoken warnings end up in the video, so use vibration first and speak only for serious problems. | **Yes** |
| 3 | **Favourite people.** Large buttons such as "Send to Grandma" after upload. | Parents, seniors | Sharing takes too many steps | M | Android's share sheet needs no contacts permission **[J]**. The user always presses send. Private videos cannot be shared by link **[V]**, so explain that and offer the choice. | **Yes** |
| 4 | **Time-left display.** "About 40 minutes left on this phone", plus a warning at minute 13 on unverified channels. | All | Storage fills up, or a long video is rejected | S | The estimate depends on quality. Link to YouTube's own verification page. | **Yes** |
| 5 | **Wi-Fi only, with "Send now anyway".** | All | Surprise mobile data bills | S | None | **Yes** |
| 6 | **Undo window.** Ten seconds to cancel before a new video is sent. | Parents, seniors | A pocket or embarrassing recording goes online | S | Also strengthens the consent record. | **Yes** |
| 7 | **Plain-words privacy.** "Only me", "People with the link", "Everyone". Choosing "Everyone" needs a second confirmation. | Parents, seniors | Children's videos made public by accident | S | YouTube requires all three choices to be clearly shown **[V]**. Show the YouTube term under ours. | **Yes** |
| 8 | **Uninstall and phone-change check.** "2 videos are only on this phone", with Save to phone. | All | Losing videos with the app | S | Android does not let an app block its own removal **[J]**, so show this in the gallery and settings. Saving to the phone may let Google Photos pick the video up, so say so. | **Yes** |
| 9 | **Home-screen record button (widget).** | Parents | Missing the moment | M | The tap should open the camera screen. Never record invisibly. | v1.1 |
| 10 | **Automatic titles.** "Sunday 14 June, morning", editable before sending. | All | Hundreds of videos called VID_2026... | S | User must keep final control of the text **[V]**. No child names or places by default, because titles can be seen by others. | v1.1 |
| 11 | **Pause and resume** in one recording. | Parents, teachers | Many short clips instead of one | S | CameraX supports it **[V]**. A paused state could be mistaken for recording, so it needs its own look and voice. | v1.1 |
| 12 | **Set up for a parent.** A helper completes setup, then settings are locked behind a simple gate. | Seniors | Settings changed by accident, many support calls | M | The senior signs in to their own account and agrees. | v1.1 |
| 13 | **Big-text, high-contrast mode** with full TalkBack support. | Seniors, low vision | Small, unclear controls | M | Basic accessibility belongs in v1. This is the extra mode on top. | v1.1 |
| 14 | **Hands-free start.** A 10-second timer, or a Bluetooth or volume key. | Families, solo speakers | Nobody left to hold the phone | S | Works while the app is open. Always-listening voice control is not recommended. | v1.1 |
| 15 | **"On this day" memories,** made on the phone. | Parents, grandparents | Videos are never watched again | M | YouTube data must be refreshed or deleted within 30 days **[V]**, so use our own local recording dates. | Later |
| 16 | **Family playlist.** New videos join one list the family bookmarks. | Families | Sending a new link every time | M | Needs a broader permission and 50 quota units per video **[V]**. Anyone with the list link can pass it on. | Later |
| 17 | **Trim start and end** before sending. | All | Ten seconds of floor at the start | M | Must run before upload. | Later |
| 18 | **Second backup** to the user's own drive or SD card. | Careful users | YouTube is not a true backup: videos are re-compressed and accounts can be closed **[J]** | L | More permissions and a second set of failures. | Later |

### v1 shortlist
Ideas 1-8. Six are small and two are medium. If time is short, keep 1, 2, 6 and 7: they prevent lost videos and accidental exposure.

### Ideas we advise against
- **Kids mode, or marketing to children.** A child-directed app may not upload to YouTube **[V]**.
- **Secret or screen-off recording.** High risk of misuse, and likely trouble with Google Play **[J]**.
- **Playing YouTube videos in the background or with the screen off.** Not allowed **[V]**.
- **Splitting long videos automatically.** Uses several uploads from the shared 100.
- **Charging people to watch videos.** Not allowed **[V]**. Charging for the app itself is allowed.

### Children's privacy
- Suggest **private or unlisted**, and let the user choose. Never preselect public.
- A family video that merely shows children is not automatically "made for kids". The test is whether it is aimed at children **[V]**. Ask one plain question in setup, with a per-video change. The user is responsible for the answer.
- YouTube warns against videos of minors in private spaces such as bathrooms or bedrooms **[V]**. A one-line tip during setup is enough.
- In Play Console choose adult age groups, and keep store pictures aimed at parents.
- Never send titles, links, thumbnails or names to Sentry or PostHog.

## 3. App name

**Rules.** YouTube forbids "YouTube", "YT" and any variant in an app name, and logos that look similar. Saying "works with YouTube" in the description is allowed **[V]**. "Tube" alone is not mentioned, so we avoid it. We also avoid "Nest", because it is a Google camera brand.

**How it appears:** MECRES on the line above, product name below. Never "by Mecres".

**How we checked.** Google Play (US store, English), Apple App Store (US, Germany, India), web search, and .com/.app registration records. "Free" means no registration record was found on 2026-12-23.

| Name | Works across languages? | What we found | Verdict |
|---|---|---|---|
| **OneCorder** | Short. "One" and "recorder" are widely understood. Says one button, one job. | No exact match. Similar: "1Recorder" (iOS voice recorder), "OneRec" (iOS screen recorder), "OneMob Recorder" (iOS video). .com and .app free. | **Recommended** |
| **Camolino** | Easy to say, friendly, suggests camera. Slightly playful, so keep the design adult. | No exact match. Similar: "Camojojo" (trail camera app). .com and .app free. | **Alternative** |
| Familycorder | Clear in English, long, and narrows the audience | No exact match. Near: "FamilyCorner" on Play. .com and .app free. | Possible |
| Tapcorder | Clear in English | No exact match, but close to "TapRecorder", an iOS call recorder. .com and .app free. | Possible, weaker |
| Recolino | Easy to say, meaning unclear | No exact app match. One letter from "Ricolino", a sweets brand. .com and .app free. | Possible, weaker |
| Rekordi | Reads as "record" in many languages | Too close to "Rekord" and "Rekordo: Screen Recorder" on Play. | Reject |
| Vidolino | Easy to say, clearly video | In use: vidolino.de is a German teaching portal with explainer videos. vidolino.com leads there. | Reject |
| Vidnest | Easy to say | "Vidnest - Media Downloader" is on Google Play, and it contains "Nest". | Reject |

Also ruled out because apps already use them: OneTake, Clipnest, Filmo, Kinora, Keepreel, Recly, Vidamo, Videlo, Rekova.

**Why OneCorder.** It describes the product, has an adult tone for parents and seniors, and had no exact match in our checks. Its weakness: descriptive names are harder to protect as trademarks **[J]**. Camolino is more distinctive but explains less. Do not translate the name. Translate only the line under it, for example "Record once. Safe on your channel."

> **This is not a trademark clearance.** It is a quick search of stores, web and domains. It did not search trademark registers directly, and app stores differ by country. Before paying for a logo or domain, have a professional search the US, EU, UK and India registers in software classes 9 and 42. Ask native speakers to check the name in the 35 languages.

## 4. Decisions for you
1. Name: decided, Mecres Camcorder.
2. Is the v1 shortlist (ideas 1-8) approved?
3. Which privacy choice should setup suggest? We advise unlisted if sharing with family matters most, private if safety matters most.

## Sources
- YouTube API: [branding](https://developers.google.com/youtube/terms/branding-guidelines), [developer policies](https://developers.google.com/youtube/terms/developer-policies), [change history](https://developers.google.com/youtube/v3/revision_history), [quota costs](https://developers.google.com/youtube/v3/determine_quota_cost), [audits](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits), [video fields](https://developers.google.com/youtube/v3/docs/videos)
- YouTube Help: [privacy](https://support.google.com/youtube/answer/157177), [15-minute limit](https://support.google.com/youtube/answer/71673), [made for kids](https://support.google.com/youtube/answer/9528076), [child safety](https://support.google.com/youtube/answer/2801999)
- Google Play: [Families policy](https://support.google.com/googleplay/android-developer/answer/9893335)
- Android: [app storage](https://developer.android.com/training/data-storage/app-specific), [CameraX video](https://developer.android.com/media/camera/camerax/video-capture)
- Name conflicts: [vidolino.de](https://vidolino.de), [Vidnest](https://play.google.com/store/apps/details?id=com.wahastudios.vidnest), [TapRecorder](https://apps.apple.com/us/app/id1456118747), [1Recorder](https://apps.apple.com/us/app/-/id6754315235), [OneMob Recorder](https://apps.apple.com/app/id1640919380)
