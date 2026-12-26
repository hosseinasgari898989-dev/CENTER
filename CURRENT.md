## 2026-12-26 — rubika-agent PR #348 live test results (owner report)

- **Passed:** `///` with voice, video and link; result list; «بیشتر»; number pick.
- **Failures:** 5 of 11 `///` jobs failed (4 `timeout`, 1 `download_failed`).
- **`/تست ابزارها`:** the direct upload failed for both song and dl.
- **Next:** investigate MEGA `/Rubika-Agent` failed/staging/state files (report first, delete nothing), then one combined Draft PR for the failures.

## 2026-12-26 — rubika-agent PR #348 merged; Worker deployed; live tests pending

- **PR / merge:** [rubika-agent PR #348](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/348) received an independent **MERGE** verdict and was squash-merged. Approved head: `da7f7630c9bd80688f99f0c2aa9bc681f5442b58`. Merge commit: `28485b5c7fe51515b21aac5c517b5c01354f01b8`.
- **Seven required checks on the exact approved head:** all completed with **success**: `checks`, `brain-tests`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)`.
- **Deploy Worker:** [run #51925034105](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51925034105) completed with **success** on merge commit `28485b5c7fe51515b21aac5c517b5c01354f01b8`. Both `Validate Cloudflare API token` and `Deploy Worker` steps succeeded.
- **Live tests: PENDING**
  1. Run `/تست ابزارها`.
  2. Reply `///` to a voice/video post and verify the bot sends the identified song, NOT the member's own voice/video back.
  3. Verify the result list, `بیشتر`, and number-pick flow.

---

## 2026-12-26 — rubika-agent PR #347 merged; Worker deployed

- **PR / merge:** [rubika-agent PR #347](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/347) received an independent **MERGE** verdict and was squash-merged. Approved head: `6783bae5bd49c73558b61bcbb7904400d7d9afc0`. Merge commit: `2d48cb987d2d562a00431dec5b97eeebb4406984`.
- **Seven required checks on the exact approved head:** all completed with **success**:
  - `checks` — success ([run #51852028667](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51852028667)).
  - `brain-tests` — success ([run #51852028548](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51852028548)).
  - `console-browser-smoke` — success ([run #51852028603](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51852028603)).
  - `CodeQL` — success ([check #160307081609](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/160307081609)).
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all success ([workflow run #51852025898](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51852025898)).
- **Deploy Worker:** [run #51852595331](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51852595331) succeeded on merge commit `2d48cb987d2d562a00431dec5b97eeebb4406984`. Both `Validate Cloudflare API token` and `Deploy Worker` steps succeeded.
- **PR #346 live test (owner report): PASSED** — the owner reported that the manual Telegram song test passed.
- **PR #347 live test: PENDING** — test the `///` result list, «بیشتر», and number-choice flow with the real Telegram bot.
- **Default state:** the `///` finder is OFF by default.

---

## 2026-12-25 — rubika-agent PR #346 merged; manual Telegram test only

- **PR / merge:** [rubika-agent PR #346](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/346) was independently reviewed with verdict **MERGE** and squash-merged. Approved head: `808503a55dce2050e35a5e8c0f206a9a59a390d7`. Merge commit: `717f363b5f575ba487dd7910ad3f781ff006220c`.
- **Seven required checks on the exact approved head:** all completed with **success**:
  - `checks` — success ([run #51698131991](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51698131991)).
  - `brain-tests` — success ([run #51698131985](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51698131985)).
  - `console-browser-smoke` — success ([run #51698131983](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51698131983)).
  - `CodeQL` — success, no new alerts ([check #159813066563](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/159813066563)).
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all success ([run #51698129114](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51698129114)).
- **Scope / deploy:** exactly six files changed; none are under `src/**`. A Cloudflare Worker deploy is **not expected and was not run**.
- **Test status:** this PR adds a **manual-only Telegram Web test**, separate from the Rubika bot. The new workflow was **not run** during this task. A real Telegram live test remains **PENDING**.
- **Owner action:** add the new repository secret `TG_WEB_SESSION` before running the manual test. The secret was **not** created or changed by this task.
- **Non-blocking follow-ups:**
  1. ffmpeg stderr may print the downloaded file name in the public Actions log.
  2. Chrome and ffmpeg inherit `TG_WEB_SESSION` in their process environment.
  3. rubika-agent PR #345's live test remains **PENDING**; the current handoff still identifies Bold/Quote rendering in `sendMessage`, `editMessageText`, and `sendFile` as awaiting live verification.
- No secret, repository variable, gate, destination, Worker setting, or `wrangler.jsonc` was changed. No workflow was manually dispatched or rerun.

---

## 2026-12-25 — Handoff: PR #345 merged, Worker deployed; live test pending

### Read first (any AI)
The owner is not a programmer: reply in short simple Persian, one next step at a time. Live GitHub `main` and this file win over chat memory. One builder, a separate reviewer (PROMPT 5). Never ask for secrets in chat.

### PR #345 (rubika-agent) — merged and deployed; live test pending
- PR [#345](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/345) was reviewed and squash-merged. Approved head: `2d9146e403364e890b2b2dcff26c6c8d6573f6d9`; merge commit: `8e58d7cba85697d57cd0a54e7256aca57fc9b9b1`.
- All 7 required checks succeeded on the exact approved head:
  - `checks` — success ([run #51693596547](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51693596547)).
  - `brain-tests` — success ([run #51693596754](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51693596754)).
  - `console-browser-smoke` — success ([run #51693596641](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51693596641)).
  - `CodeQL` — success ([check #159797960629](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/159797960629)).
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all success ([run #51693592128](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51693592128)).
- **Deploy Worker:** [run #51695468456](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51695468456) succeeded on merge commit `8e58d7cba85697d57cd0a54e7256aca57fc9b9b1`. Both `Validate Cloudflare API token` and `Deploy Worker` steps succeeded.
- **Previous review:** SHA `8818c8e` was **DO NOT MERGE** because the direct and cached song layouts, quality question, and name-only message were incomplete. These were fixed in `2d9146e`. A non-Shazam link is now labelled `لینک آهنگ`.
- **Live test: PENDING** — Bold/Quote rendering in `sendMessage`, `editMessageText`, and `sendFile`.
- **Minor follow-up:** the song video question wording differs slightly from the approved preview.
- **Rollback:** if messages stop arriving, revert this merge commit through a PR. No direct change to `main`.
- No limit, secret, variable, gate, destination, or `wrangler.jsonc` change was made.

### Owner-approved order
1. Bugs (in #345). 2. Message design (in #345). 3. Small manual Telegram test in GitHub Actions, not connected to the bot (later PR). 4. Telegram song finder with on/off switch, current finder as backup. 5. Telegram downloader, after its bot is tested.
SelfBot (maxrubika) was recorded on 2026-12-24 as next priority; its place relative to steps 3-5 is not confirmed: ask the owner.

### Message design (owner approved the preview)
- Bold and Quote through Rubika `metadata.meta_data_parts` (offsets in UTF-16 units; live test needed, also for editMessageText).
- Header: 𝔓𝔒𝔓𝔜 𝔓𝔏𝔄𝔜𝔗ℑ𝔐𝔈 ✦ 🎧 آهنگ (downloader: ✦ 📥 دانلودر), then ✫───୨୧───✫. Song footer: ♡ 〇 ⎙ ➣  ˡⁱᵏᵉ ᶜᵒᵐᵐᵉⁿᵗ ˢᵃᵛᵉ ˢʰᵃʳᵉ
- Song with link: title, artist, bold quote warning, bold "⬇️ دانلود آهنگ:" + MEGA link, expiry line, then "🔎 شزم:" + Shazam link LAST. Direct song: same without warning and MEGA link.
- Progress: bold "🎵 جستجوی آهنگ", done steps ✅, current step ⏳.
- Video question: bold title, quote "روی همین پیام ریپلای کن: بله یا نه", "⏱ ۳ دقیقه فرصت داری". Quality question: bold "🎞 کیفیت ویدیو؟", "۳۶۰ ┃ ۴۸۰ ┃ ۷۲۰", quote "روی همین پیام فقط عدد را ریپلای کن".
- All errors and warnings: bold quote title (❌ / ⏳ / ⌛ / ⚠️) and one plain line below.
- Note: `song_cache` stores old captions; handle them in the redesign.

### Telegram stage (report from another AI; not checked by the builder)
- api_id/api_hash could not be obtained. Working on the phone only: secondary account + headless Chromium + Telegram Web + bot @musicforrubikabot.
- After sending a link, a button must be pressed so the bot identifies and sends the song (button text contains «شناسایی»; for search results the first button with «—»).
- Passed: audio clip, YouTube, Shorts, TikTok, name search. Failed: Instagram photo post. Not tested: Reels, real Rubika voice/video, GitHub Actions, long runs, bot limits.
- Before using in the project: close the open debug port, verify the chat strictly, no links/replies/screenshots in public logs, separate login for Actions, the browser profile is full account access.
- Code and report are on the owner's side (`telegram-music-finder.md`), not in any repo.

### Open PRs seen on 2026-12-25 (titles only, contents not reviewed)
- rubika-agent (13): #345; #339 Termux SelfBot probe; dependabot #340 #284 #283 #282 #280; #212 #211 #210 #166 #23 #17.
- CENTER (3, before this one): #130 (#342 record), #124 (#338 record), #58 (TikTok TEST queue).
- GitHub reported 44 vulnerabilities on rubika-agent main at push time (5 critical, 24 high, 15 moderate): review separately.

### How PRs are made now
A Python script from Claude runs in Termux (exact-text edits, tests, push, draft PR) with a fine-grained token that expires 2027-01-01. A package.json in the Termux home made Node load the tests as CommonJS; the script adds its own package.json next to the clone.

---

## 2026-12-24 — PR #344 merged; Cloudflare Worker deploy verified

- **PR / merge:** [PR #344](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/344) received the reviewer MERGE verdict and was squash-merged. Approved head: `3509864138b318254c356844759fd227745a1066`. Merge commit: `a22cb265f4aae0070602e41aafc59c6be12680d9`.
- **Seven required checks on the approved head:** all succeeded — `checks` ([run #51584255168](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51584255168)), `brain-tests` ([run #51584254971](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51584254971)), `console-browser-smoke` ([run #51584254967](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51584254967)), `CodeQL` ([check #159433832484](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/159433832484)), and `Analyze (actions)`, `Analyze (javascript-typescript)`, `Analyze (python)` ([run #51584245063](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51584245063)). The `checks` unit-test step ran 1,179 tests. All five requested tests were `ok`, none skipped.
- **Deploy:** [Deploy Cloudflare Worker #51593499178](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51593499178) ran on merge commit `a22cb265f4aae0070602e41aafc59c6be12680d9` and completed successfully. Both `Validate Cloudflare API token` and `Deploy Worker` steps were `success`.
- **Preparing-message backlog:** root cause remains NOT proven. Keep the existing backlog item OPEN until the owner tests the behavior live. PR #344 improves cleanup handling but does not establish the historical cause.
- **Non-blocking follow-up:** the song cache-hit path in `src/song_intake.js` still calls `rb(env, "deleteMessage", ...)` directly (verified on main).
- **Unverified possible cause to check later:** the duplicate-link reply in `src/dl_intake.js` is sent through `throttled(...)` as a separate reply (text: «این لینک همین حالا در حال آماده‌سازی است»). It may persist without being removed; this is unverified and is NOT recorded as the proven root cause.

---

## 2026-12-24 — Owner goals recorded (not planned, not approved, not built)

- **Status:** These are owner-recorded goals only. They are not approved implementation plans, not scheduled, and not built.
- **NEXT PRIORITY:** SelfBot (maxrubika Messenger), following the PHASE2 plan P3. Planning comes first.
- **Backlog, after SelfBot:**
  1. Send TikTok edits to Rubika in the highest possible quality; compress only above about 30–40 MB. The exact limit is undecided.
  2. After posting, inspect the whole video with ffmpeg for duplicate edits and remove a duplicate from the channel. This reopens the 2026-12-23 decision. False-match risk remains; automatic deletion versus owner confirmation is undecided.
  3. The downloader status message "در حال آماده‌سازی" may remain after delivery. Root cause is NOT proven; keep this backlog item OPEN until the owner completes a live test after PR #344. The PR adds delete-failure logging and a rejected-delete edit, but does not prove the historical cause.
  4. TikTok video https://www.tiktok.com/@prot0typee_/video/7676853601704201480 keeps returning for owner review after rejection. Cause unknown.
- **Observation:** After rubika-agent PR #343, several Rubika `upload_file` failures (HTTP 504 and SERVER_ERROR) were logged; MEGA link fallback worked. Cause unknown.

---

## 2026-12-24 — rubika-agent PR #343 squash-merged; Cloudflare Worker deployed successfully

- **PR:** [rubika-agent #343](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/343) was squash-merged on 2026-12-24. Approved PR head: `d54b15c111d2fe51042d32fcb0346613076e82fc`. Merge commit: `6b02abb5762a0297982a6771d90ecdc4d14d40c8`.
- **Seven required checks on the exact PR head:** all completed with `success`:
  - `checks` — success ([run #51530341740](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51530341740)).
  - `brain-tests` — success ([run #51530341749](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51530341749)).
  - `console-browser-smoke` — success ([run #51530341770](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51530341770)).
  - `CodeQL` — success, “No new alerts in code changed by this pull request” ([check #159255236887](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/159255236887)).
  - `Analyze (actions)` — success.
  - `Analyze (javascript-typescript)` — success.
  - `Analyze (python)` — success (the three Analyze checks completed in [run #51530336179](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51530336179)).
- **Deploy Cloudflare Worker:** [run #51534001455](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51534001455) completed with `success` on merge commit `6b02abb5762a0297982a6771d90ecdc4d14d40c8`; token validation and the `Deploy Worker` step both succeeded.
- **Follow-ups:**
  1. `PHOTO_UPLOAD_FAILED_TEXT` in `src/dl_api.js` (and its comment) is now reachable only by an old runner; clean it up later.
  2. Song upload over the phone bridge has no 10 MB cap (only the downloader has that cap); a song upload failure over the bridge counts toward link-only mode.
  3. The Python runner does not check the `link` mark response. If the job has already expired, the MEGA file can be left without a corresponding `dl_links` row.
  4. Not live-tested yet: song link delivery, photo-post links, link-only mode, and actual `error_log` rows.

---

## 2026-12-24 — rubika-agent PR #342 squash-merged; Worker and Pages deployments succeeded

- **PR:** [rubika-agent #342](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/342) was squash-merged on 2026-12-23 at 20:56 UTC. PR head: `f65e63c3b0bc8ca9c7ab35b5a06e2fe16f008b4b`. Merge commit: `268d07a25ad4e0ffb451032cb4cab7f51a428e06`.
- **Seven required checks on the exact PR head:** all completed with `success`: `checks`, `brain-tests`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)`.
- **Deploy Cloudflare Worker:** [run #51436218158](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51436218158) completed with `success` on merge commit `268d07a25ad4e0ffb451032cb4cab7f51a428e06`; the `Deploy Worker` step succeeded.
- **Web console Pages:** [GitHub Pages build and deployment #51436216124](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51436216124) completed with `success`; both the `build` job and `Deploy to GitHub Pages` step succeeded.
- **Non-blocking follow-ups:**
  1. The PV resend list can include an item that had a `not_sent_`/`rubika_rejected_` attempt in the past but later failed for another reason.
  2. The PV resend SQL filter is mocked in tests; add a real SQLite test later.
  3. If no new video is sent successfully, two old failing `not_sent_` items can keep stopping the run before other waiting items are tried.
- **Smart-upload-fallback coordination:** completed by [rubika-agent PR #343](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/343), created from the post-#342 main baseline. PR #343 also updates `agent/source/song_download.py`.

---

## 2026-12-23 — Smart upload fallback + full error log (completed by rubika-agent PR #343)

- **Status:** Implemented and squash-merged in rubika-agent PR [#343](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/343) on 2026-12-24. The implementation is deployed; see the 2026-12-24 merge/deploy entry above. Remaining verification and follow-ups are listed there.
- **Downloader smart fallback:** After repeated Rubika upload failures, enter link-only mode. Probe direct upload again after some runs or elapsed time, and return to direct uploads after a successful probe. Files above the configured size limit must always use a link and must never be counted as upload failures. Detect unstable/intermittent upload availability (on/off) and use increasing wait intervals so users are not kept waiting and the bot does not retry pointlessly.
- **Song finder smart fallback:** Apply the same mode/probe/backoff logic. PR #343 implements MEGA link fallback for failed song uploads using the `MEGA_DL` account and its cleanup process.
- **Song-name result on delivery failure:** If the song was identified but delivery fails, tell the user the identified song name.
- **Recognition input:** Attempt to receive the voice/video for song recognition on every request. Do not retain or remember a previous recognition mode. Give this intake step its own clear error message.
- **Truthful failure reasons:** User-facing messages must report the actual failure reason. Say “too large” only when the file really exceeds the applicable size limit; apply the same rule to songs.
- **MEGA link delivery:** For both video and song, delete the status message and send the MEGA link as a **new reply to the user's original request message**. Do not edit the status message into the link.
- **Mode/status consistency:** `/ابزارها` and all status screens must show the current delivery mode and remain consistent with the help texts and `LIMITS.md`.
- **Full safe error log:** Log errors from all features in a D1 table, with an index and automatic cleanup. Capture the maximum safe diagnostic detail: feature, stage, route (`bridge` or `direct`), HTTP status, Rubika status, and exception. The records must be readable by Claude and ChatGPT. Never store tokens, secrets, or URLs.
- **Evidence / unknown cause:** Media download run #146 is evidence: bridge ON, 3.7 MB file, and four upload failures. The cause of those failures is still **unknown**; do not present a suspected cause as established.
- **Coordination:** PR [#342](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/342) was merged before PR #343 was created. PR #343 was based on the post-#342 main baseline and contains the smart-upload implementation.

## 2026-12-23 — TikTok duplicate posts: cause found; bot back ON

- **Duplicate posts:** Owner reports the same TikTok video about 3 times. D1 shows 3 separate items from source fluxx841 with the same title (VERSION OF HUGGY WUGGY): external_id 7722287897071619335 (sent 00:38 UTC), 7722357560203824392 (05:06), 7722373899547200775 (07:06). Near-identical size, different sha256, each has its own message id. Most likely the source reposted the same edit and dedup treated them as new; the videos were not visually compared.
- **PV pause request:** Owner reports the PV publishing-pause attempt failed with `publishing_control_request_invalid`; this error was not independently reproduced.
- **Daily queue workflow:** `.github/workflows/daily-queue-processor.yml` is `active` (enabled) in GitHub Actions (verified 2026-12-23 08:35:05 UTC).
- **Bot-off state:** Cloudflare D1 `panel_state` showed `bot_off=true` and `publishing_paused=true`, both last updated at `2026-12-23 07:40:48 UTC`. This is the verified stored state at that timestamp.
- Owner turned the bot ON: bot_off=false, publishing_paused=false at 2026-12-23 08:19:14 UTC (the OFF state above was 07:40:48 UTC).
- Media download run #145 (07:11 UTC, bridge OFF): 4.6 MB video, 4 upload failures, fell back to MEGA link.
- **CENTER PR #127:** Squash-merged on 2026-12-23; merge SHA `b298f5a8859a2caa0dbe8f28c594988f3f69ad65`. Documentation-only update to this incident entry; no deployment required or run.
- **rubika-agent PR #342:** Still open and not merged; `brain-tests` failed on head `af80cbf457931fec94d019c143b2fdf22f93b926` with Node `ERR_UNSUPPORTED_RESOLVE_REQUEST` resolving `./console_tiktok.js` from a `data:` module.

## 2026-12-23 — rubika-agent PR #341 merged

- **Merge:** [rubika-agent #341](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/341) was squash-merged. Head: `c7614f0bd663cba5f1b9ab48c360f5ae2f05c808`. Merge SHA: `46b8d2a256a611828a74a2f7597a85a60878c17e`.
- **Reviews:** First review: DO NOT MERGE (an upload outage moved unsent items to `failed`). Second separate review of the fixed head: MERGE.
- **Behavior:** Pre-send `not_sent_` upload failures stay queued; the run stops after 2 consecutive ones. Owner-confirmed TikTok batch retry added (max 20 per request). `LIMITS.md` updated.
- **Checks:** all 7 core checks success on the head above:
  - `checks` — success ([run #51066453580](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51066453580)).
  - `brain-tests` — success ([run #51066453363](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51066453363)).
  - `console-browser-smoke` — success ([run #51066453274](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51066453274)).
  - `CodeQL` — success ([check #157676158101](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/157676158101)).
  - `Analyze (actions)` — success.
  - `Analyze (javascript-typescript)` — success.
  - `Analyze (python)` — success (the three Analyze checks are in [run #51066446720](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51066446720)).
- **Deploy Worker:** [run #51184633434](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/51184633434) completed with success on merge SHA `46b8d2a256a611828a74a2f7597a85a60878c17e`; the deploy job and `Deploy Worker` step both succeeded.
- **Non-blocking follow-ups:** (a) `not_sent_` items have no retry cap or expiry; two permanently failing items next to each other can stall the TikTok queue (workaround: skip them on the console queue page). (b) A single `not_sent_` item adds no error to the run report. (c) Each retry downloads and stages the video again.
- **Owner-approved PR 2 (not built yet):** PV resend for TikTok send-stage failures only; auto-send queued items after upload recovers; song error logging; `music_transcode_failed` logging; console connection status and alerts; help texts and `LIMITS.md` consistency.
- **Suggested for PR 2 (needs owner approval):** retry cap for `not_sent_` items.

## 2026-12-18 — rubika-agent PR #338 merged

- **PR:** [rubika-agent #338](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/338) was already squash-merged. Merge commit: `fcba808a600a8c7abf9dd4828b57e6eef89050aa`.
- Stabilized the Phase-two query-count test and added design-only `docs/selfbot/CONTRACT.md`. No limit changed; no implementation approval for S0-S4.
- **S1 note:** In S1, add `is_bot` to the list of fields the adapter must never set.

## 2026-12-18 — PR #337 squash-merged; Termux bridge command added to console

- **Merge:** [rubika-agent PR #337](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/337) was squash-merged. Merge SHA: `6579efd993f6b693ec01ab571ac0d73121ebf1f9`.
- **PR head:** `ba5f25185281629e0c6c63ea120df652c5f6107a`.
- **Console:** Added a copyable Termux bridge start command and a copy button to the web console page "راهنمای قطعی IP" (`docs/console/v2.html`).
- **Tests:** Added `tests/test_console_bridge_cmd.py` and one Playwright assertion in `tests/console_playwright_smoke.py`.
- **Seven core checks at merge:** all seven were `success` on the exact PR head:
  - `checks` — success (run [#50200179725](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50200179725); the failed job attempt was rerun and passed).
  - `brain-tests` — success (run [#50200179764](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50200179764)).
  - `console-browser-smoke` — success (run [#50200179886](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50200179886)).
  - `CodeQL` — success ([check #154819570823](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/154819570823)).
  - `Analyze (actions)` — success.
  - `Analyze (javascript-typescript)` — success.
  - `Analyze (python)` — success (the three Analyze checks were in run [#50200176799](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50200176799)).
- **PR checks summary:** The PR page showed `7 of 8 checks passed`. The identity of the eighth/non-green item is **not verified** by the available check-run records: GitHub's API lists the `Cloudflare Workers and Pages` and `DeepSource` suites as `queued`, each with zero check runs, while the seven core check runs above are all successful. I cannot reliably map the UI's eighth item to one of those two suites.
- **Separate reviewer verdict:** `unknown`; the PR review endpoint returned no reviews and the issue-comment endpoint returned no comments.
- **Deploy Worker:** not required, no `src/**` change. The merged PR diff contains only `docs/console/v2.html`, `tests/console_playwright_smoke.py`, and `tests/test_console_bridge_cmd.py`.
- **Limits:** No limit changed.
- **CI flake:** One-time failure at `tests/worker.test.mjs:2786`: `Phase-two regression` counted 16 D1 statements for `p_report`, above the maximum of 15. Only that job was rerun and passed; [run #50200179725](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50200179725).

## 2026-12-18 — PR #336 Selfbot reachability probe merged; manual probe completed (DC unreachable)

- **Merge:** `hosseinasgari898989-dev/rubika-agent` PR #336 (Selfbot reachability probe) was squash-merged. Merge SHA: `aef27e8acdec364731b453a312fb823d9c2fdfc0`.
- **Deploy:** `Deploy Cloudflare Worker` run #107 completed successfully on that merge SHA; the `Deploy Worker` step is `success`. Run: https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50184922717
- **Manual Selfbot probe:** Dispatched once by the owner on `main`; run #1 completed at `2026-12-17T23:45:08Z`. [Run link](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50185916359). Run/job/steps are marked `success`, but the actual reachability check returned `ok: false`: GitHub Actions DC lookup failed with `URLError`; Cloudflare Worker DC lookup timed out (`TimeoutError`); no API host was obtained, so the API endpoint itself was not tested.
- **Raw step log — Probe from GitHub Actions:**
```text
2026-12-17T23:44:40.0591100Z ##[group]Run python3 - <<'PY'
2026-12-17T23:44:40.0591794Z python3 - <<'PY'
2026-12-17T23:44:40.0592301Z import json, urllib.request, urllib.error
2026-12-17T23:44:40.0592877Z from urllib.parse import urlparse
2026-12-17T23:44:40.0593565Z def call(url, data=None):
2026-12-17T23:44:40.0594246Z     req = urllib.request.Request(url, data=data, headers={"content-type": "application/json"})
2026-12-17T23:44:40.0594974Z     try:
2026-12-17T23:44:40.0595483Z         with urllib.request.urlopen(req, timeout=15) as r:
2026-12-17T23:44:40.0596327Z             return r.status, r.read()
2026-12-17T23:44:40.0596927Z     except urllib.error.HTTPError as e:
2026-12-17T23:44:40.0597430Z         return e.code, b""
2026-12-17T23:44:40.0597905Z try:
2026-12-17T23:44:40.0598411Z     status, body = call("https://getdcmess.iranlms.ir/")
2026-12-17T23:44:40.0599131Z     print("dc status", status)
2026-12-17T23:44:40.0599617Z     info = json.loads(body)["data"]
2026-12-17T23:44:40.0600189Z     api = info["API"][str(info["default_api"])]
2026-12-17T23:44:40.0600767Z     host = urlparse(api).hostname or ""
2026-12-17T23:44:40.0601428Z     if urlparse(api).scheme == "https" and host.endswith((".iranlms.ir", ".rubika.ir")):
2026-12-17T23:44:40.0602174Z         print("api", host, "status", call(api, b"{}")[0])
2026-12-17T23:44:40.0602685Z     else:
2026-12-17T23:44:40.0603155Z         print("unexpected api host")
2026-12-17T23:44:40.0603688Z except Exception as e:
2026-12-17T23:44:40.0604148Z     print("failed:", type(e).__name__)
2026-12-17T23:44:40.0604645Z PY
2026-12-17T23:44:40.0939229Z shell: /usr/bin/bash -e {0}
2026-12-17T23:44:55.8186427Z failed: URLError
```
- **Raw step log — Probe from Cloudflare Worker:**
```text
2026-12-17T23:44:55.8383987Z ##[group]Run curl -sS --max-time 40 -H "Authorization: ***" https://rubika-agent.h98609294.workers.dev/api/brain/selfbot/probe
2026-12-17T23:44:55.8384760Z curl -sS --max-time 40 -H "Authorization: ***" https://rubika-agent.h98609294.workers.dev/api/brain/selfbot/probe
2026-12-17T23:44:55.8417640Z shell: /usr/bin/bash -e {0}
2026-12-17T23:44:55.8417872Z env:
2026-12-17T23:44:55.8418150Z   AGENT_API_TOKEN: ***
2026-12-17T23:44:55.8418558Z ##[endgroup]
2026-12-17T23:45:05.9661835Z {
2026-12-17T23:45:05.9663186Z   "ok": false,
2026-12-17T23:45:05.9663831Z   "dc": {
2026-12-17T23:45:05.9664153Z     "error": "TimeoutError"
2026-12-17T23:45:05.9664464Z   },
2026-12-17T23:45:05.9664851Z   "api": null
2026-12-17T23:45:05.9692882Z }
```
- **Core checks before merge:** `checks`, `brain-tests`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` were all `success` on PR head `64dac08ab344cd49e68481d933bcc43cf15caf1a`.
- **Previously missing merged PR record after the 2026-12-14 entry:** PR #333 — `feat: phone bridge for Iran-IP access (relay, console section, Worker and Actions routing)` — merge SHA `aaa587594fcff2723b5607b7e50fd5239cee10c5`.

## 2026-12-18 — Phone bridge live test reported successful; SelfBot work started

- Owner reports the phone bridge live test succeeded.
- Owner reports (from @TheMAXRubika, not independently verified by us) that Rubika fixed webhook delivery to foreign-hosted bots; outgoing calls from GitHub Actions are still unverified.
- SelfBot work has started. SelfBot runs on the phone (Termux) while Rubika blocks foreign IPs (probe PR #336: Actions and Worker cannot reach getdcmess.iranlms.ir); a direct no-phone mode is built later and cannot be live-tested until Rubika accepts foreign IPs. No separate Worker.
- [rubika-agent PR #336](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/336) (read-only SelfBot reachability probe) is **MERGED**; merge SHA: `aef27e8acdec364731b453a312fb823d9c2fdfc0`. All 7 checks were green on head `64dac08ab344cd49e68481d933bcc43cf15caf1a`.

## 2026-12-17 — PR #333 squash-merged; Deploy Worker succeeded

- [PR #333](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/333) was squash-merged after the separate reviewer conversation returned MERGE. Confirmed PR head SHA: `261a3cd4314da450716bcc63dc85d81bb1acd5e6`. Merge SHA on `main`: `aaa587594fcff2723b5607b7e50fd5239cee10c5`.
- **Seven core checks on the exact PR head: all completed with success:** `checks`, `brain-tests`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)`.
- **Deploy Worker:** [run #50064977515](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/50064977515) ran on merge SHA `aaa587594fcff2723b5607b7e50fd5239cee10c5` and completed with **success**. The deployed Worker health smoke check also completed with success.
- **Scope:** The bridge was not activated and no phone live test was performed. No secret, repository variable, gate, or Worker setting was changed by this task.
- **Non-blocking follow-ups (not changed in this merge):**
  a) The relay skips messages that arrived while Termux was stopped because every process start drains history. Document this behavior in `agent/relay/README_FA.md`.
  b) The poller can re-read a non-empty `getUpdates` page without `next_offset_id` in a loop; during drain, this could replay updates.
  c) Update `LIMITS.md` to state that `getUpdates` traffic is not counted in the relay daily cap.
  d) The inline script in `.github/workflows/rubika-publish-smoke.yml` does not call `install_requests_bridge()`.
  e) The poller repeats on HTTP 400/413 responses from `/bridge/in`.
  f) The relay follows upstream redirects.
  g) Verify the bridge override against `rubka==8.1.7`.
  h) The bridge has not yet been live-tested on the phone.
- [CENTER PR #121](https://github.com/hosseinasgari898989-dev/CENTER/pull/121) was closed without merging as superseded by [PR #122](https://github.com/hosseinasgari898989-dev/CENTER/pull/122). Closing comment: `Superseded by #122.` Its older `DO NOT MERGE` entry below is preserved as history.

## 2026-12-15 — PR #333 (phone bridge): review verdict DO NOT MERGE, fix in progress (3 of 4 commits done)
- Verdict from the reviewer conversation: DO NOT MERGE. Good: URL regex identical in JS and Python, no new D1 table, default route stays direct, unknown send result never resent, 10 MB direct-send cap in bridge mode, LIMITS.md bridge section present.
- Blocking problem: POST /bridge/in only reached the owner panel (processBridgeUpdate). handleArtEvent ran only for /panel/hook/. In bridge mode group messages (downloader, song //, quality question, art) and PV commands /دانلود /آهنگ were NOT processed. Old /bridge/in tests sent only a fake {update_id}. The relay re-forwards an update after an error or timeout.
- Fix on the same branch feat/bridge-selfbot-console: commit 1 `ffa715c7a49f616d16d3938fb60b39c72a4e9fd1` (src/art_intake.js: handleArtBody extracted from handleArtEvent, webhook behaviour unchanged); commit 2 `6f0a6b2bdc6febc308a5e6c59cc7ae86ce74fced` (src/worker_entry.js: /bridge/in goes through handleBridgeIn, then handleArtBody, then falls back to processBridgeUpdate); commit 3 `2aaeeb84b8d817a34b348bd23ee65e64359b8651` (new tests/bridge_in_check.mjs + tests/test_bridge_in.py with real NewMessage shapes: wrong secret 401; group "/ <instagram link>" = one dl_jobs row and one dispatch; same update twice = one job; owner PV "/دانلود وضعیت" answered; "/menu" falls through without a job; bridge off 403). Commit 4 (LIMITS.md rows for Worker 10-12 s vs relay 60 s timeouts and what works in bridge mode, plus PR description update) is being done.
- Facts found: normalize() (src/owner_panel.js) already accepts the real getUpdates NewMessage shape; processBridgeUpdate lives in src/owner_panel.js; dedup uses firstSeen keys in panel_events shared by webhook and bridge.
- CI: the tests of commit 3 were desk-checked only (ChatGPT cannot run tests); final CI result of the last head must be read again before review.
- Optional later PR: relay-originated errors (429 relay_daily_cap, 401, 403, 413) mean nothing was sent but try_send treats them as uncertain; in agent/common/rubika_route.py file_request should check the host before get_route().
- Rule reminder: a NEW reviewer conversation must run PROMPT 5 again on PR #333 only after all 7 core checks are success on the final head. Then, after merge and a successful Deploy Worker: live test (console test button, turn the bridge on, send one message in the group, confirm webhook and getUpdates never process it twice).
- Not changed: no gate, secret, destination channel, group ID, wrangler.jsonc or limit value.
- Next: finish commit 4, new reviewer conversation (PROMPT 5), then live test. After that: Phase 2 PR 4 (SelfBot, deferred), Step 3 (AI budget), Step 4b (permanence), Step 5 (consistency), Step 6 (PROMPT 7).

## 2026-12-14 — PR #334 safe webhook GET/HEAD probes squash-merged; Deploy Worker succeeded

- **Merge:** [rubika-agent PR #334](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/334) (`fix: accept safe GET and HEAD webhook probes`) was squash-merged on 2026-12-14. Merge SHA: `4c72c1b7cabdbf1917ed2578fb5d83b2aba29621`.
- **Files:** `src/owner_panel.js` and `tests/worker.test.mjs`.
- **Behavior:** A valid hook URL answers HTTP 200 to GET and HEAD without processing an event; POST behavior is unchanged. No limit changed.
- **Deploy Worker:** [Deploy Cloudflare Worker run #49252763345](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/49252763345) (run #105) completed with `success`; the `deploy` job and `Deploy Worker` step both completed with `success`.

## 2026-12-14 — Phase 2: combined bridge PR in progress (branch feat/bridge-selfbot-console), SelfBot deferred

- **Owner decisions today:** SelfBot uses a SEPARATE spare account; secret name `SELFBOT_SESSION` (value only in Termux/GitHub Secrets, never in chat); backup MEGA secrets `MEGA_BK_EMAIL` / `MEGA_BK_PASSWORD`; Vault stays only for backups; daily relay data cap 300 MB (changeable); ONE combined PR with separate commits.
- **Termux tests (owner, Iran IP):** `maxrubika==1.22.1` and `pycryptodome` install and import OK in Termux (Python 3.14); `getMe`, `getUpdates`, `requestSendFile` OK from the phone; upload host `messengerg2f1.rubika.ir` reachable from the phone; webhook state while `getUpdates` works is **UNVERIFIED**. `rubka==8.1.7` hardcodes the base URL (`rubka/api.py`, `config.py`, `asynco.py`), so the combined PR overrides it at runtime with a test.
- **Deploy note:** Deploy Worker uses `wrangler deploy --keep-vars` and does not push secrets. `PHONE_RELAY_SECRET` (32+ chars) must be added by the owner in GitHub Secrets AND in Cloudflare (Worker `rubika-agent` > Settings > Variables and Secrets > Secret). Not yet done unless reported.
- **Branch / commit status:** Branch `feat/bridge-selfbot-console`, based on main `ad1c0d3fd03725a507391059be7cb5db52b6e977`. Commits done (not yet CI-tested, no PR): 1) route helper `04465c865f9f095e6e03d588637074d922f42692`; 2) Worker bridge API `ff291b76b4a8fb446916b1812c234da5dfe70b53`; 3) console controls `9d6a290fa6f68609a4cffad56b456bfc0473f207`. Remaining: 4a `agent/common/rubika_route.py` + parity test; 4b Python callers one file per step (`art_publish`, `rubika_vault`, `owner_console`, `media_download`, `song_download`, rubka URL override, bridge direct-send cap min(`RUBIKA_DL_MAX_MB`,10)); 4c `PHONE_RELAY_SECRET` (name only) in every workflow that talks to Rubika, one per step; 5a relay `agent/relay/phone_relay.py` + tests; 5b `start_relay.sh` + `README_FA.md`; 6 `LIMITS.md`, OWNER_HELP/README texts, PR description, open PR (no merge). 36 orphan blobs from an aborted commit 4 exist and must NOT be reused.
- **SelfBot is DEFERRED:** In `maxrubika==1.22.1` (commit `175d0fb4`) `Messenger.get_updates()` starts a WebSocket and returns `None` (push model, no offset); only `Bot.get_updates(offset_id, limit)` gives a batch and `next_offset_id`; Messenger uses `edit_message`/`delete_message` and `get_me` via `get_user_info`. A SelfBot needs an explicit adapter contract (in-memory queue of pushed updates, own offset, dedup, reconnect, uncertain handling) defined by Claude first. SelfBot-in-GitHub-Actions without a phone is also a later PR (needs foreign-IP access to test). The console shows SelfBot as disabled ("به‌زودی"); `/api/bridge/config` accepts only `bot_kind` "api".
- **Working rule for builders:** ChatGPT tool runs were cut by the tool-call limit. Work in small steps (max about 8 tool calls), commit, report short, wait for the owner's "ادامه". Read the current file text before each edit; if it differs, paste it back instead of forcing it.
- **Next:** Step 4a on the branch.

## 2026-12-14 — Phase 2: code inventory for the combined bridge+SelfBot PR

**Inventory baseline:** `hosseinasgari898989-dev/rubika-agent/main`, commit `6e2a7335596c28ec1c66f9a9ab1734eaea8ec548`. This is a read-only source inventory. No rubika-agent file, branch, secret, variable, gate, destination, group ID or Wrangler configuration was changed by this task.

### 1) Owner invite code: creation and use

Creation is in `src/console_api.js`, under `sub === "/owners/invite"` and POST. Exact code:

```js
if (sub === "/owners/invite" && m === "POST") {
  const parsed = await readJson(request);
  if (!parsed.ok) return fail(parsed.error, parsed.status);
  const inviteCode = "INV-" + randomHex(16).toUpperCase();
  const codeHash = await sha256Hex(inviteCode);
  const expiresAt = new Date(Date.now() + 60 * 60 * 1000).toISOString();
  await auditMutation([
    env.DB.prepare("INSERT INTO console_owner_invites (code_hash, expires_at) VALUES (?, ?)").bind(codeHash, expiresAt),
  ], "console_owner_invite", { expires_at: expiresAt, lifetime_minutes: 60 });
  return json({ ok: true, invite_code: inviteCode, expires_at: expiresAt }, 201);
}
```

The plaintext code is returned once by the console API; only its SHA-256 hash is stored in `console_owner_invites`. It expires after 60 minutes.

The only consumer found is `tryClaim(env, ev)` in `src/owner_panel.js`. It is reached when a private text message matches `/claim <code>`. Exact lookup and grant transaction:

```js
const codeHash = await sha256Hex(supplied);
const now = new Date().toISOString();
const invite = await env.DB.prepare("SELECT id FROM console_owner_invites WHERE code_hash = ? AND used_at IS NULL AND expires_at > ?")
  .bind(codeHash, now).first();
if (!invite) {
  await setState(env, "claim_fails", Number(await getState(env, "claim_fails", "0")) + 1);
  await send(env, ev.chat, "❌ کد دعوت نامعتبر یا منقضی شده است.");
  return;
}
const label = "ناظر " + idTail(ev.chat);
const results = await env.DB.batch([
  env.DB.prepare("UPDATE console_owner_invites SET used_at = ?, used_by = ? WHERE id = ? AND used_at IS NULL AND expires_at > ?")
    .bind(now, ev.chat, invite.id, now),
  env.DB.prepare("INSERT INTO console_owners (chat_id, label, role, enabled, claimed_at, last_seen_at) SELECT ?, ?, 'viewer', 1, ?, ? WHERE changes() = 1")
    .bind(ev.chat, label, now, now),
  env.DB.prepare("INSERT INTO brain_events (item_id, level, code, details_json) SELECT NULL, 'info', 'console_owner_claim', ? WHERE changes() > 0")
    .bind(JSON.stringify({ method: "invite", role: "viewer" })),
]);
```

This requires the original owner to have been set already. A valid invite is marked used and linked to the claiming chat; a `viewer` row is inserted into `console_owners`. It is one-use. No use of `console_owner_invites` for browser-console login was found.

### 2) Webhook registration and getUpdates

Worker constants in `src/owner_panel.js`:

```js
const RUBIKA_API = "https://botapi.rubika.ir/v3";
const HOOK_TYPES = ["ReceiveUpdate", "ReceiveInlineMessage", "ReceiveQuery"];
```

Webhook registration is `registerWebhook(env, origin)`:

```js
async function registerWebhook(env, origin) {
  const s = await hookSecret(env);
  for (const type of HOOK_TYPES) await rubika(env, "updateBotEndpoints", { url: `${origin}/panel/hook/${s}/${type}`, type });
  return HOOK_TYPES;
}
```

It is called by the owner command `/register` and by the authenticated/setup-guarded GET route `/panel/setup`. The latter returns the registered hook types. Incoming POSTs are accepted at `/panel/hook/<40-hex-secret>/<ReceiveUpdate|ReceiveInlineMessage|ReceiveQuery>`, validated, normalized, then passed to `processEvent`.

No call to `setEndpoint`, no endpoint-removal/delete call, and no webhook deletion function were found in current `src/*.js` or `agent/**/*.py`. The Worker uses `updateBotEndpoints` as shown above.

The only `getUpdates` implementation/caller found is Python `agent/brain/owner_console.py`:

```py
def get_updates(self, offset_id: str | None) -> dict[str, Any]:
    payload = {"limit": MAX_UPDATES_PER_POLL}
    if offset_id:
        payload["offset_id"] = offset_id
    return self.call("getUpdates", payload)
```

`MAX_UPDATES_PER_POLL = 20`. Its caller is `OperationsConsole.poll_once()`:

```py
def poll_once(self) -> dict[str, Any]:
    state = self.control.get_state()
    offset_id, mode = decode_console_state(state.get("offset_id"))
    self._rubika_offset = offset_id
    self.conversation_state = mode
    response = self.bot.get_updates(offset_id)
    data = response.get("data")
    if not isinstance(data, dict):
        raise OwnerConsoleError("rubika_updates_invalid_shape")
    updates = data.get("updates", [])
    if not isinstance(updates, list):
        raise OwnerConsoleError("rubika_updates_invalid_shape")
    stats = {
        "updates_received": len(updates),
        "answered": 0,
        "ignored": 0,
        "duplicates": 0,
        "uncertain": 0,
        "bootstrapped": False,
        "offset_advanced": False,
    }
    next_offset = data.get("next_offset_id")
    valid_next_offset = (
        isinstance(next_offset, str)
        and 1 <= len(next_offset) <= MAX_UPDATE_ID_CHARS
    )

    # Baseline an existing bot cursor before handling messages from an old backlog.
    if offset_id is None:
        if valid_next_offset:
            self._rubika_offset = next_offset
            self.control.set_offset(encode_console_state(next_offset, self.conversation_state))
            stats["offset_advanced"] = True
        stats["bootstrapped"] = True
        stats["ignored"] = len(updates[:MAX_UPDATES_PER_POLL])
        return stats

    for update in updates[:MAX_UPDATES_PER_POLL]:
        if not isinstance(update, Mapping):
            _log_update_diagnostic(update)
            stats["ignored"] += 1
            continue
        result = self.process_update(update)
        if result in {"answered", "answered_unconfirmed"}:
            stats["answered"] += 1
        elif result == "uncertain":
            stats["uncertain"] += 1
        elif result == "duplicate":
            stats["duplicates"] += 1
        else:
            stats["ignored"] += 1

    if valid_next_offset:
        self._rubika_offset = next_offset
        self.control.set_offset(encode_console_state(next_offset, self.conversation_state))
        stats["offset_advanced"] = True
    return stats
```

On first poll with no cursor, the code stores the returned cursor and ignores that historical batch. Later polls process at most 20 updates and persist the next cursor.

`.github/workflows/owner-console-poll.yml` has `workflow_dispatch` only; it has no `schedule:` trigger. Its command is:

```yaml
- name: Poll owner console once
  run: python -m agent.brain.owner_console --once
```

Therefore it performs one polling pass per manual workflow invocation; it is not a continuous poll and has no automatic interval configured.

### 3) Worker Rubika callers in src/*.js

All 32 current `src/*.js` files were checked. The Rubika transport helpers/direct caller found are:

| File | Function | Base URL construction |
|---|---|---|
| `src/art_api.js` | `rb(env, method, payload)` | module constant `RUBIKA_API = "https://botapi.rubika.ir/v3"`; concatenates `RUBIKA_API + "/" + env.RUBIKA_TOKEN + "/" + method` |
| `src/art_group.js` | `rb(env, method, payload)` | same module constant + token + method concatenation |
| `src/art_ids.js` | `rb(env, method, payload)` | same module constant + token + method concatenation |
| `src/art_intake.js` | `rb(env, method, payload)` | same module constant + token + method concatenation |
| `src/dl_api.js` | `rb(env, method, payload)` | same module constant + token + method concatenation |
| `src/dl_intake.js` | exported `rb(env, method, payload)` | same module constant; trims `env.RUBIKA_TOKEN`, then concatenates |
| `src/song_intake.js` | exported `rb(env, method, payload)` | inline literal `"https://botapi.rubika.ir/v3/" + env.RUBIKA_TOKEN + "/" + method` |
| `src/owner_panel.js` | `rubika(env, method, payload, options)` | module constant + token + method concatenation; adds event freshness checks and timing/error handling |
| `src/d1_guard.js` | `notifyOwner(env, text)` | direct fetch to template URL `${RUBIKA_API}/${env.RUBIKA_TOKEN}/sendMessage` |

Exact representative helper code from `src/dl_intake.js`:

```js
export async function rb(env, method, payload) {
  const token = typeof env?.RUBIKA_TOKEN === "string" ? env.RUBIKA_TOKEN.trim() : "";
  if (!token) return { ok: false, data: null };
  try {
    const res = await fetch(RUBIKA_API + "/" + token + "/" + method, {
      method: "POST", headers: { "content-type": "application/json" },
      body: JSON.stringify(payload), signal: AbortSignal.timeout(10000),
    });
    const data = await res.json().catch(() => null);
    return { ok: res.ok && data && data.status === "OK", data };
  } catch { return { ok: false, data: null }; }
}
```

The song intake exception is an inline hardcoded URL:

```js
const res = await fetch("https://botapi.rubika.ir/v3/" + env.RUBIKA_TOKEN + "/" + method, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify(payload),
  signal: AbortSignal.timeout(10000),
});
```

The owner-panel transport is:

```js
async function rubika(env, method, payload, { skipFreshnessCheck = false } = {}) {
  ...
  res = await fetch(RUBIKA_API + "/" + env.RUBIKA_TOKEN + "/" + method, {
    method: "POST", headers: { "content-type": "application/json" },
    body: JSON.stringify(payload), signal: AbortSignal.timeout(12_000),
  });
  ...
}
```

These wrappers call Bot API methods including `sendMessage`, `editMessageText`, `editMessageKeypad`, `deleteMessage`, `sendFile`, `updateBotEndpoints`, and `setCommands` as applicable. Worker code uses `getUpdates` nowhere. Several `sendFile` calls only re-send an existing Rubika `file_id`; they are not byte uploads from the Worker.

**Shared helper assessment:** one shared Worker transport helper could provide a configurable base URL (for example, read `env.RUBIKA_API_BASE_URL` and fall back to the current fixed default). The existing wrappers would still need to retain their different contracts: `owner_panel.js` event-freshness/timing behavior, the `{ok,data}` convention in downloader/song wrappers, and `d1_guard.js`'s fail-soft notification behavior. This is an inventory finding, not an implementation.

### 4) Python callers and workflows

The following Python modules contain Bot API / `rubka.Bot` calls, or the Rubika upload/send flow. Secret names are listed, never values.

| Python file | Function(s) | Secret names used / passed |
|---|---|---|
| `agent/brain/owner_console.py` | `RubikaBotAPI.call/get_updates/send_message/edit_*`; `OperationsConsole.poll_once` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN` |
| `agent/brain/owner_notify.py` | `_make_rubika_bot`, `send_owner_notification`, `send_tiktok_owner_review_notifications` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN` for Worker requests |
| `agent/source/draft_run.py` | `main` / poll delivery using `Bot._post("sendPoll")` and `send_message` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `agent/source/art_publish.py` | `_rubika`, `_upload`, `main` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID` when selected, `AGENT_API_TOKEN` |
| `agent/source/media_download.py` | downloader send helpers; imports `_rubika` and `_upload` from `art_publish` | `RUBIKA_TOKEN`, `AGENT_API_TOKEN`; workflow also supplies `DL_INSTAGRAM_COOKIES`, `YT_COOKIES`, `MEGA_DL_EMAIL`, `MEGA_DL_PASSWORD` for download/storage, not Rubika authentication |
| `agent/source/song_download.py` | song job send helpers; imports `_rubika` and `_upload` | `RUBIKA_TOKEN`, `AGENT_API_TOKEN`, `YT_COOKIES` |
| `agent/brain/rubika_publisher.py` | `RubikaPublisher.__init__`, `_send_uploaded_media`, `send_media` | `RUBIKA_TOKEN`, destination supplied by caller (`RUBIKA_CHANNEL_GUID` or selected channel value) |
| `agent/brain/mob_x_rubika.py` | `_bot`, `upload_preview_media`, `_send_file_once`, `send_owner_preview`, `send_test_channel_once` | `RUBIKA_TOKEN`; owner destination is supplied by caller from `RUBIKA_OWNER_CHAT_ID` |
| `agent/brain/mob_x_link_processor.py` | `process_job`, `process_one` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN`; workflow also supplies MEGA and AI credentials for those separate services |
| `agent/brain/mob_x_link_publisher.py` | `publish_one` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `RUBIKA_CHANNEL_GUID`, `AGENT_API_TOKEN` |
| `agent/brain/mob_official_trial.py` | `run_trial` and publisher path | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, optionally `RUBIKA_MAIN_CHANNEL_GUID`, `AGENT_API_TOKEN` |
| `agent/brain/e2e_from_report.py` | `run_one`, via `RubikaPublisher` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `AGENT_API_TOKEN` |
| `agent/brain/channel_read_probe.py` | `run`, `rubka.Bot.get_me/get_chat` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID` |
| `agent/brain/main_channel_preflight.py` | `run_preflight`, `rubka.Bot.get_me/get_chat` | `RUBIKA_TOKEN`, `RUBIKA_MAIN_CHANNEL_GUID` |
| `agent/rubika_preflight.py` | `run`, `rubka.Bot.get_me/get_chat` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID` |
| `agent/source/quiz_publish.py` | `run`, owner notifications via `owner_notify._make_rubika_bot` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN` |
| `agent/source/theory_publish.py` | `run`, owner notifications via `owner_notify._make_rubika_bot` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN` |
| `agent/storage/rubika_vault.py` | `RubikaVaultProvider._call`, `upload`, `download`, `delete` | `RUBIKA_TOKEN`; vault chat ID comes from the provider configuration in `STORAGE_PROVIDERS_JSON` (repository variable, not a secret) |
| `agent/storage/router.py` | `_parse_provider`, `build_storage`, `wrap_storage` | passes `RUBIKA_TOKEN` into the Rubika provider; reads `STORAGE_PROVIDERS_JSON` (variable) |
| `agent/storage/d1_backup.py` | `run`, `provider.upload` | `RUBIKA_TOKEN`, `AGENT_API_TOKEN`; `STORAGE_PROVIDERS_JSON` is a variable |
| `agent/storage/vault_smoke.py` | `find_vault`, `run`, provider upload/download/delete | `RUBIKA_TOKEN`; `STORAGE_PROVIDERS_JSON` is a variable |

Other orchestration modules such as `agent/brain/queue_worker.py` and `agent/brain/e2e_batch_from_report.py` read configuration/guards or coordinate publishing; the actual Bot API send/upload occurs in the publisher modules listed above. No other `agent/**/*.py` Bot API caller was found in the repository-wide scan.

Workflow inventory (schedule/manual trigger, invoked code, and Rubika-related secret names):

| Workflow | Trigger | Python/inline Rubika caller | Secret names |
|---|---|---|---|
| `.github/workflows/art-publish.yml` | cron `23 5-20 * * *` + manual | `agent.source.art_publish` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/brain-e2e-dispatch.yml` | manual | `agent.brain.e2e_batch_from_report` / downstream e2e publisher | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `MEGA_EMAIL`, `MEGA_PASSWORD`, `RELAY_BASE_URL`, `RELAY_API_TOKEN` |
| `.github/workflows/ci.yml` | manual dispatch for Rubika preflight job | `agent.rubika_preflight` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID` |
| `.github/workflows/d1-backup.yml` | cron `17 3 * * *` + manual | `agent.storage.d1_backup` | `RUBIKA_TOKEN`, `AGENT_API_TOKEN` |
| `.github/workflows/daily-queue-processor.yml` | cron `0 7 * * *` + manual | inline `rubka.Bot.get_me/get_chat`, `agent.brain.owner_notify`, `agent.brain.queue_worker` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID`, `MEGA_EMAIL`, `MEGA_PASSWORD`, `RELAY_BASE_URL`, `RELAY_API_TOKEN` |
| `.github/workflows/media-download.yml` | manual | `agent.source.media_download` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `DL_INSTAGRAM_COOKIES`, `YT_COOKIES`, `MEGA_DL_EMAIL`, `MEGA_DL_PASSWORD` |
| `.github/workflows/mob-official-trial.yml` | manual | `agent.brain.mob_official_trial` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID` |
| `.github/workflows/mob-x-link-processor.yml` | cron `*/5 * * * *` + manual | `agent.brain.mob_x_link_processor`, `agent.brain.mob_x_link_publisher`, `agent.brain.owner_notify` | `AGENT_API_TOKEN`, `MEGA_EMAIL`, `MEGA_PASSWORD`, `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `GROQ_API_KEY`, `OPENROUTER_API_KEY` |
| `.github/workflows/mob-x-news-production.yml` | cron `7 */5 * * *` + manual | `agent.brain.owner_notify`, `agent.brain.mob_official_trial`, `agent.brain.mob_x_link_publisher` | `AGENT_API_TOKEN`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/owner-console-poll.yml` | manual only; no schedule | `python -m agent.brain.owner_console --once` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID`, `AGENT_API_TOKEN` |
| `.github/workflows/owner-daily-digest.yml` | cron `5 7 * * *` + manual | `agent.brain.owner_notify --event daily_digest_start` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/owner-digest-refresh.yml` | cron `7,22,37,52 * * * *` + manual | `agent.brain.owner_notify --event digest_refresh` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/owner-notification-smoke.yml` | manual | inline Python `rubka.Bot.send_message` | `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/queue-intake.yml` | manual | `agent.brain.queue_intake` + `agent.brain.owner_notify` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/rubika-channel-read-probe.yml` | manual | `agent.brain.channel_read_probe` | `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID` |
| `.github/workflows/rubika-main-channel-preflight.yml` | manual/push | `agent.brain.main_channel_preflight` | `RUBIKA_TOKEN`, `RUBIKA_MAIN_CHANNEL_GUID` |
| `.github/workflows/rubika-publish-smoke.yml` | manual | inline Python publisher smoke | secret `RUBIKA_TOKEN` is mapped to env `RUBIKA_BOT_TOKEN`; also `RUBIKA_CHANNEL_GUID` |
| `.github/workflows/song-download.yml` | manual | `agent.source.song_download` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `YT_COOKIES` |
| `.github/workflows/source-drafts.yml` | manual | `agent.source.draft_run` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_OWNER_CHAT_ID` |
| `.github/workflows/source-quiz-publish.yml` | cron `17 5-20 * * *` + manual | `agent.source.quiz_publish`, `agent.brain.owner_notify` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID`, `MEGA_EMAIL`, `MEGA_PASSWORD` |
| `.github/workflows/source-theory-publish.yml` | cron `47 6-21 * * *` + manual | `agent.source.theory_publish`, `agent.brain.owner_notify` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `RUBIKA_MAIN_CHANNEL_GUID`, `RUBIKA_OWNER_CHAT_ID`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `MEGA_EMAIL`, `MEGA_PASSWORD` |
| `.github/workflows/storage-vault-smoke.yml` | manual | `agent.storage.vault_smoke` | `RUBIKA_TOKEN`; `STORAGE_PROVIDERS_JSON` is a variable |
| `.github/workflows/test-uncertain-media.yml` | manual | inline `RubikaPublisher` | `RUBIKA_TOKEN`, `MEGA_EMAIL`, `MEGA_PASSWORD`, `RUBIKA_CHANNEL_GUID` |
| `.github/workflows/video-e2e-trial.yml` | manual | `agent.brain.e2e_from_report` | `AGENT_API_TOKEN`, `RUBIKA_TOKEN`, `RUBIKA_CHANNEL_GUID`, `MEGA_EMAIL`, `MEGA_PASSWORD` |

The `owner-console-poll.yml` workflow is not an interval job. Each manual run invokes `--once` and performs one `getUpdates` batch (maximum 20 updates); no cron schedule exists in that workflow file.

### 5) Adding a web-console navigation section and its tests

In `docs/console/v2.html`, core registries are:

```js
const A={},V={};
document.addEventListener('click',e=>{const el=e.target.closest('[data-a]');if(el&&(el.tagName==='SELECT'||el.matches('input[type="checkbox"]')))return;if(el&&A[el.dataset.a]){e.preventDefault();Promise.resolve(A[el.dataset.a](el,e)).catch(x=>toast(em(x),'bad'))}});
document.addEventListener('change',e=>{const el=e.target;if((el.tagName==='SELECT'||el.matches('input[type="checkbox"]'))&&el.dataset.a&&A[el.dataset.a])Promise.resolve(A[el.dataset.a](el,e)).catch(x=>toast(em(x),'bad'))});
const NAV=[['dash','داشبورد','◈'],['items','آیتم‌ها','▤'],['queue','صف انتشار','☰'],['publishing','توقف اضطراری','⛔'],['hist','تاریخچه و لاگ','◷'],['ai','تماس‌های AI','✦'],['src','منابع و لینک‌ها','⎈'],['owners','مالک‌ها','♛'],['rules','قوانین','⚙'],['chan','کانال‌ها','⌁'],['jobs','کارها','⚡'],['d1','دیتابیس','⛁'],['soon','به‌زودی','◌'],['set','اتصال','⚿']];
$('#nav').innerHTML=NAV.map(n=>`<button class="nv" data-id="${n[0]}" data-a="go"><span>${n[2]}</span>${n[1]}</button>`).join('');
let cur='dash';
A.go=el=>{location.hash='#/'+el.dataset.id};
async function go(id){if(!V[id])id='dash';cur=id;document.querySelectorAll('.nv').forEach(b=>b.classList.toggle('on',b.dataset.id===id));{const on=document.querySelector('.nv.on');if(on&&on.scrollIntoView)on.scrollIntoView({block:'nearest',inline:'center'})}$('#ttl').textContent=NAV.find(n=>n[0]===id)[1];const v=$('#view');v.innerHTML='<div class="sk"></div><div class="sk"></div><div class="sk"></div>';try{const h=await V[id]();if(cur!==id)return;v.innerHTML=h;v.scrollTop=0;fx()}catch(e){if(cur!==id)return;v.innerHTML=card('⚠ خطا',`<div class="empty">${E(em(e))}<br><br><button class="btn g" data-a="reload">تلاش دوباره</button></div>`)}}
```

The convention is:
1. Add an item `[id, Persian label, icon]` to `NAV`.
2. Implement the view as `V.<id> = async () => ...`.
3. Implement interactive handlers as `A.<action> = ...`; buttons/controls use `data-a="<action>"` (and `data-id` or other data attributes as required). The document-level delegated click/change handlers invoke `A[el.dataset.a]`.
4. The route is `#/<id>`; `go(id)` looks up `V[id]` and renders it into `#view`.

Extension example from the existing files: they obtain `const R=window.RC`, then `const {V,A,NAV,...}=R`, add `V.<id>` / `A.<action>`, add the nav row with `NAV.splice(...)`, rebuild `#nav`, and call `R.go(R.cur)`.

Console-related tests in current main:

| Test | What it covers |
|---|---|
| `tests/console_playwright_smoke.py` | Offline Playwright browser smoke with a mocked Worker; console entrypoint/legacy redirect, navigation and rendering, direct route loads, desktop/mobile layout, owner-token interactions, TikTok owner review, source/channel/rules controls, job/failed-media views, and MEGA preview restrictions. |
| `tests/worker.test.mjs` | Node Worker suite; imports the console API/retry/failed-media/TikTok modules and exercises Worker routes including owner/invite and console API behavior. |
| `tests/tiktok_console.test.mjs` | Node API tests for TikTok account normalization/CRUD, dedicated unsent rows, and resend guards. |
| `tests/unsent_preview.test.mjs` | Node unit tests for the console MEGA embed URL validator (valid format and rejection cases). |
| `tests/test_owner_console.py` | Python unit tests for the separate Rubika owner-console poller: allowlisted commands, authorization, duplicate update handling, offset persistence/bootstrap, ambiguous sends, and keypad payloads. |

There is no isolated test specifically asserting the general `NAV`/`V.*`/`A.*` registration pattern; Playwright smoke verifies rendered navigation/routes and the named Node/Python suites cover their APIs and poller behavior.

### 6) panel_state reads/writes and D1 write cadence

In `src/owner_panel.js`, the main helpers are `getState`, `setState`, `setStates`, `writePanelStateValues`, and `nextPanelSeq`.

Exact read and single-key write helpers:

```js
const getState = async (env, k, d) => {
  const cache = env[PANEL_STATE_CACHE];
  if (cache?.has(k)) {
    const cached = cache.get(k);
    return cached === PANEL_STATE_MISSING ? d : cached;
  }
  const value = (await env.DB.prepare("SELECT value FROM panel_state WHERE key=?").bind(k).first())?.value ?? d;
  if (cache) cache.set(k, value);
  return value;
};
const setState = async (env, k, v) => {
  const cache = env[PANEL_STATE_CACHE];
  cache?.delete(k);
  try {
    return await env.DB.prepare(
      "INSERT INTO panel_state(key,value,updated_at) VALUES(?,?,datetime('now')) ON CONFLICT(key) DO UPDATE SET value=excluded.value, updated_at=excluded.updated_at",
    ).bind(k, String(v)).run();
  } finally {
    cache?.delete(k);
  }
};
```

Batch helpers and the event sequence writer (exact code):

```js
async function setStates(env, entries) {
  if (!Array.isArray(entries) || entries.length === 0) return [];
  const cache = env[PANEL_STATE_CACHE];
  for (const [key] of entries) cache?.delete(key);
  try {
    return await env.DB.batch(entries.map(([key, value]) => env.DB.prepare(
      "INSERT INTO panel_state(key,value,updated_at) VALUES(?,?,datetime('now')) ON CONFLICT(key) DO UPDATE SET value=excluded.value, updated_at=excluded.updated_at",
    ).bind(key, String(value))));
  } finally {
    for (const [key] of entries) cache?.delete(key);
  }
}
async function writePanelStateValues(env, entries) {
  if (!Array.isArray(entries) || entries.length === 0) return;
  const cache = env[PANEL_STATE_CACHE];
  for (const [key] of entries) cache?.delete(key);
  const placeholders = entries.map(() => "(?,?,datetime('now'))").join(", ");
  const bindings = entries.flatMap(([key, value]) => [key, String(value)]);
  try {
    return await env.DB.prepare(
      "INSERT INTO panel_state(key,value,updated_at) VALUES " + placeholders +
      " ON CONFLICT(key) DO UPDATE SET value=excluded.value, updated_at=excluded.updated_at"
    ).bind(...bindings).run();
  } finally {
    for (const [key] of entries) cache?.delete(key);
  }
}
async function nextPanelSeq(env) {
  const cache = env[PANEL_STATE_CACHE];
  cache?.delete("panel_seq");
  const row = await env.DB.prepare(
    "INSERT INTO panel_state(key,value,updated_at) VALUES('panel_seq','1',datetime('now')) " +
    "ON CONFLICT(key) DO UPDATE SET value = CAST(panel_state.value AS INTEGER) + 1, updated_at = datetime('now') RETURNING value",
  ).first();
  cache?.delete("panel_seq");
  const seq = Number(row && row.value);
  if (!Number.isSafeInteger(seq) || seq < 1) throw new PanelError("panel_seq_unavailable");
  return seq;
}
```

`recordPanelTiming` uses `writePanelStateValues` to persist `last_timings` and, when available, `last_event`.

Cron cadence: `wrangler.jsonc` currently triggers every 30 minutes (48 scheduled invocations/day). `src/d1_guard.js::runD1Guard` runs once per UTC day and writes `d1_guard_day` once; if the D1 size measurement succeeds it also writes `d1_size_bytes`; if the warning threshold is crossed it additionally writes `d1_warn_day`. That is 1–3 `panel_state` writes/day from this guard. `src/dl_cron.js::runDlLinkCleanupDispatch` writes `dl_cleanup_dispatched_at` only when expired temp links are due and the prior dispatch is at least 10 minutes old; with the 30-minute Worker cron, its theoretical maximum is 48 additional writes/day, but often zero. The workflow dispatcher reads `bot_off` and does not itself write `panel_state`.

Webhook cadence is not a fixed daily count. For accepted/processed owner events, `nextPanelSeq` writes once; `recordPanelTiming` usually writes one or two state keys; conditional channel/group probes and changed owner identity add writes; individual commands/screens can write further keys. Webhook traffic volume and event types determine the total. The code therefore does not support a single fixed “D1 writes/day” number for webhook activity.

### 7) Rubika upload paths: Vault, MEGA temp links, downloader

**Generic publisher / Art:** `agent/source/art_publish.py` uses the REST Bot API: `_rubika(token, "requestSendFile", ...)` to obtain `upload_url`; `_upload(upload_url, body, filename)` posts multipart bytes to that URL and receives a `file_id`; then `_rubika(token, "sendFile", ...)` sends that ID to the configured destination. `agent/source/media_download.py` and `agent/source/song_download.py` import/reuse `_rubika` and `_upload`.

Exact upload/send sequence from Art publisher:

```py
upload_url = _rubika(token, "requestSendFile", {"type": "Image"}).get("upload_url")
new_file_id = _upload(str(upload_url), body, "art" + str(art_id) + ".png")
sent = _rubika(token, "sendFile", {
    "chat_id": channel, "file_id": new_file_id, "text": build_caption(item.get("username")),
})
```

**Instagram/TikTok/YouTube downloader:** `agent/source/media_download.py` calls the same `requestSendFile` → `_upload` → `sendFile` path for files sent directly to the group. Current configured send cap is `RUBIKA_DL_MAX_MB` (default 40 MB, clamped to 5–100 MB). Files above that cap and within `RUBIKA_DL_LINK_MAX_MB` (default 3000 MB) go through `agent/source/dl_mega_link.py::make_link`, which uploads to MEGA `/Rubika-Agent/tmp-links` and exports a temporary URL. The Worker then posts link text through `sendMessage`; the oversized media bytes are not sent to Rubika. Temporary links are cleaned through the existing cleanup workflow.

**Song downloader:** `agent/source/song_download.py` has `MAX_FILE = 50 * 1024 * 1024` and uses the same REST `requestSendFile` → multipart `_upload` → `sendFile` pipeline; no MEGA temp-link fallback was found in this song runner.

**Mob X preview/publisher:** `agent/brain/rubika_publisher.py::RubikaPublisher._send_uploaded_media` uses the installed `rubka.Bot` methods `get_upload_url(media_type)`, `upload_media_file(upload_url, filename, path)`, then `_post("sendFile", payload)`. `agent/brain/mob_x_rubika.py::upload_preview_media` uses the same upload helpers for an owner preview and returns a reusable file ID; `_send_file_once` sends that file ID once.

**Rubika Vault:** `agent/storage/rubika_vault.py::RubikaVaultProvider.upload` performs `requestSendFile` → multipart upload to the returned host → `sendFile` to the configured private vault chat. It currently rejects images above 10 MiB and videos/other file types above 50 MiB. `agent/storage/router.py::_parse_provider` constructs this provider using `RUBIKA_TOKEN` and the chat setting in the `STORAGE_PROVIDERS_JSON` repository variable. `agent/storage/d1_backup.py::run` calls `provider.upload(..., "backup")`; `agent/storage/vault_smoke.py::run` does an upload/download/hash-check/delete round trip.

For later bridge planning, the byte-upload points to cap are the Python `_upload` helper path, the SDK `upload_media_file` paths in the publisher/Mob preview modules, and `RubikaVaultProvider.upload`. Worker-side `sendFile` calls in art/downloader/song/owner-panel intake often re-use an existing Rubika `file_id` rather than uploading raw bytes; those should be distinguished from actual upload streams when designing the relay limit.

### Owner decisions and proposed bridge requirements (not implemented)

- Both `diag/actions-tunnel-reach` and `diag/rubika-reach` were deleted manually by the owner. The current read-only branch inventory for `rubika-agent` has no remaining `diag/` branches.
- Everything must be manageable from the web console.
- Two bots: the main Bot API bot and a SelfBot built on maxrubika.
- When Rubika accepts foreign IPs again, both bots must work without the phone. The SelfBot then runs as a GitHub Actions polling job, not in real time.
- While Rubika blocks foreign IPs, the Termux bridge is the fallback.
- Default route remains `direct`.
- One combined PR, with separate commits for each part. This is an owner decision and was reviewed in a separate conversation.
- In bridge mode, files pass through the phone (owner estimate: about 2x the file size in data transfer). Plan: lower the direct-send cap while bridge mode is active; add a configurable relay daily MB cap (proposed 300 MB/day, changeable); send big files as MEGA link text only.
- The 300 MB/day relay cap and the bridge-specific direct-send cap are proposals/requirements, not current implemented limits.

### Termux test results

Termux tests (owner ran, Iran IP, 2026-12-14):
- pip install maxrubika==1.22.1 works in Termux (Python 3.14); import OK; pycryptodome OK.
- rubka==8.1.7 hardcodes API_URL = https://botapi.rubika.ir/v3 in rubka/api.py, rubka/config.py and rubka/asynco.py (BASE_URLS dict has only the key "botapi"); there is no setting to change the base URL. The combined PR must override the constant (monkeypatch) and add a test that proves the URL really changed.
- From the phone: getMe OK; getUpdates returned data (webhook registration state NOT checked, so 'getUpdates works while a webhook is set' is still UNVERIFIED; before enabling the bridge the relay/console must check the webhook and handle it); requestSendFile OK; upload host messengerg2f1.rubika.ir reachable from the phone (HTTP 500 to a bare GET, i.e. the server answered).
- Not tested yet: Worker reaching the trycloudflare URL; SelfBot login/session; real file upload size limit (owner-reported ~100 MB, unverified).


**Merge record:** CENTER PR #119 was merged as `c906b4cf00491e1101e724ccb398253344fa2cdc`. It added the Phase 2 bridge+SelfBot code inventory and owner-provided Termux test findings to this file. **Deploy result:** N/A — documentation-only change; no Worker deployment was required.

---

## 2026-12-14 — Phase 2: bridge tests passed, build order set (no code changed on main)

a) **Tunnel test (PR #332):**
- PR #332 was test-only, then closed without merge: `state=closed`, `merged=false`. Workflow run: [49164862901](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/49164862901).
- GitHub Actions reached the Termux Cloudflare quick tunnel using `cloudflared --protocol http2` on all 3 attempts. Exact results:
  - `try 1 http=200 time=0.708833` — body: `relay-test-ok`
  - `try 2 http=200 time=0.312190` — body: `relay-test-ok`
  - `try 3 http=200 time=0.306256` — body: `relay-test-ok`
- DNS resolved to `2606:4700::6810:e784` and `2606:4700::6810:e684` for `wrestling-discussions-specialized-oak.trycloudflare.com`.
- `rubika-agent/main` stayed at `a850ba3156e4550a8abf37126017f5e5ad25aa0b`.
- **TASK 1 cleanup result:** both `diag/actions-tunnel-reach` and `diag/rubika-reach` are still present. A read-only search confirmed neither has an open PR, and neither is `main`. Deletion was unavailable through the connected free GitHub tools: generic `fetch` supports GET only, and no branch/ref DELETE operation is exposed. No DELETE request was sent, so there is no GitHub HTTP error response. Owner must delete each manually via **Code → Branches → trash icon**.

b) **Termux / Rubika reachability:**
- Owner-tested from Termux on the phone with an Iran IP and per-app VPN bypass configured for Termux: Termux reaches Rubika and the Cloudflare Worker.
- `getUpdates` delivers normal messages. Without an offset, it returns old history; 3858 updates were seen.
- Inline (glass) button presses produced 0 new updates.
- GitHub Actions cannot reach `botapi.rubika.ir` or `messengerg2f1.rubika.ir`; evidence is Rubika-Agent PR #331, closed and not merged.

c) **Web console login, tokens, and routes:**
- Web Console login works without Rubika.
- `docs/console/v2.html` stores the Worker URL and two tokens in browser storage:
  - `AGENT_API_TOKEN`: viewer + Actions.
  - `OWNER_WEB_TOKEN`: mutations; must be at least 32 characters and different from `AGENT_API_TOKEN`.
- All 54 console routes in `src/console_api.js`, `src/console_retry.js`, `src/console_failed_media.js`, and `src/console_tiktok.js` were checked; none calls Rubika.
- `POST /owners/invite` only creates an `INV-` code: its hash is stored in D1 and it expires after 1 hour. Where/how that code is used afterwards was NOT checked.

d) **Glass-button dependencies in bridge mode:**
- These will NOT work until a later PR:
  - Art approve/reject/no-name/block buttons in `src/art_intake.js`, using callbacks `art_ok_`, `art_no_`, `art_nc_`, `art_b_`, `art_g_`. There is no text command for art approve/reject.
  - Mob X final publish/edit/no-caption/reject in `src/owner_panel.js`, using `p_mob_*` callbacks. There is no web-console route for final approval.
- These DO work:
  - TikTok review through the web console.
  - TikTok review in PV via `/review` or `/بازبینی`, with text decisions and the text `تأیید`.
  - All read-only console sections.

e) **Owner decisions:**
- Add an **Activate bot** section with a Bot API bot choice or a SelfBot built on maxrubika. SelfBot is a backup and has fewer limits.
- Add an **Activate with bridge** section: owner runs commands in Termux; Termux prints the tunnel link very clearly; owner pastes it into the web console and turns the chosen bot on through the bridge. When Rubika again accepts foreign IPs, owner turns the bridge off.
- Default route stays `direct`.
- Glass buttons are not required in bridge mode.

f) **Build order — separate small PRs, each with a separate reviewer (PROMPT 5):**
1. **Termux relay:** forward only to Rubika hosts; require `PHONE_RELAY_SECRET`; never log the token; print the tunnel link clearly; provide one simple start command. For incoming updates: skip old history on first start, save the offset, and forward updates only while the bridge is on.
2. **Worker + console bridge section:** paste link, on/off, and status. Accept only `https://<name>.trycloudflare.com` (the bot token is sent there). Apply identical validation in JavaScript and Python with a parity test. Use `panel_state` keys only.
3. **Python/Actions outgoing through the bridge:** `art_publish` shared client, vault, `owner_console`, rubka users, and smoke workflow.
4. **SelfBot + the Activate bot choice.**
- Unknown send result = `uncertain`; never resend.
- No new D1 table.

g) **Unverified — check before/inside the PRs:**
- `getUpdates` behavior while a webhook is set.
- Whether the Worker can reach the `trycloudflare.com` URL.
- `rubka==8.1.7` base-URL override.
- `pip install maxrubika` in Termux, including `pycryptodome`.
- File download host.
- SelfBot with GitHub Actions + Cloudflare: a Worker cannot run Python and Actions is not a 24/7 host, so listening will probably need Termux. Agree with the owner before PR 4.
- Owner invite-code usage.

h) **Still to confirm with owner:**
- Vault is only for backups.
- Backup MEGA secret names; proposed names: `MEGA_BK_EMAIL` / `MEGA_BK_PASSWORD`.
- Which account is the SelfBot.

i) **Fact corrections:**
- Combined PR #327 (D, F, E, H, LIMITS.md, G) was merged on 2026-12-11; merge commit `dcecfe1b4a644e3fa2e12539983056f1e592f1a7`.
- Audit items A–J are all closed.
- Handoff v5 still lists Step 1 as pending; that is stale.
- Latest merged PR on `rubika-agent/main` is #330.
- PR #329 was closed by owner decision.
- Step 3 (AI token protection) and Step 4b remain after Phase 2 and are not approved.

j) **Read-first list for any AI:**
- `PROJECT_RULES.md`
- `END_OF_WORK_PROMPTS.md`
- Newest `RUBIKA_HANDOFF_*.md` (v5, partly stale)
- `PHASE2_TERMUX_SELFBOT_BACKUP_2026-12-13.md`
- `PHASE2_BRIDGE_DECISIONS_2026-12-14.md` (this supersedes the 2026-12-13 file)
- Then this `CURRENT.md`
- GitHub `main` is authoritative over any file.

k) **Next:** Claude writes the plan for PR 1 (Termux relay); owner approves it; then PR 1.

---

## 2026-12-13 — Phase 2: P0 tests done, phone relay plan APPROVED by owner (no code changed on main)
- For any AI continuing: read PROJECT_RULES.md, END_OF_WORK_PROMPTS.md, the newest RUBIKA_HANDOFF_*.md and PHASE2_TERMUX_SELFBOT_BACKUP_2026-12-13.md in the Claude project, then this file. Owner is not a programmer: short simple Persian.
- Test PR rubika-agent #331 (closed, not merged): from GitHub Actions, botapi.rubika.ir and messengerg2f1.rubika.ir (upload host) resolve DNS but HTTPS times out. So all Rubika traffic, files included, must go through the phone. Branch diag/rubika-reach may still need deleting.
- Phone (Iran IP): v2 VPN per-app bypass for Termux works (loc=IR; Worker and botapi return 200) while the VPN stays on for Claude/ChatGPT. cloudflared quick tunnel works with --protocol http2 (QUIC blocked); the test page opened from the browser over VPN.
- URL inventory: botapi.rubika.ir hardcoded in 9 src/*.js files, agent/source/art_publish.py, agent/storage/rubika_vault.py, agent/brain/owner_console.py, .github/workflows/owner-notification-smoke.yml; other code uses rubka==8.1.7 (URL override unverified). Upload/download URLs are returned by Rubika at runtime.
- Approved design: relay in Termux behind the tunnel, default route stays "direct". Separate small PRs: (1) Termux relay + incoming updates + phone URL registration; (2) Worker outgoing + console switch direct/phone + phone status (panel_state keys, no new table, about 300 D1 writes/day); (3) Python/Actions outgoing. New secret PHONE_RELAY_SECRET approved (owner creates it, never in chat). Unknown send result = uncertain, never resend.
- Unverified: whether getUpdates delivers inline button presses; getUpdates while a webhook is set; Worker and Actions reaching the trycloudflare URL.
- Still to confirm with owner: Vault only for backups; backup MEGA secret names; SelfBot account.
- Next: test incoming updates and inline buttons from Termux, then PR 1.

## 2026-12-13 — Incident: Rubika Bot API unreachable from outside Iran; Phase 2 planned (no code changed)
- Evidence (2026-12-12): Worker rubika-agent healthy (353 webhook POSTs all 200, zero Worker errors, D1 about 10.9% rows read / 1.3% rows written, Workers about 1.2%). Last incoming webhook 2026-12-12 08:07:04 UTC. GitHub Actions failed on getMe: NameResolutionError for botapi.rubika.ir (run 48958319535, manual workflow_dispatch).
- Owner-reported: Rubika currently accepts the Bot API only from Iranian IPs (also affects foreign-IP accounts); believed temporary. From the owner's phone (Iran IP, Termux) both the Worker URL and https://botapi.rubika.ir/ returned HTTP 200. cloudflared quick tunnel on the phone: QUIC blocked, HTTP/2 needed (retry result not confirmed).
- Decision: no code, secret, gate or variable was changed. Owner has no budget for paid servers/proxies.
- Phase 2 plan (not approved, not built): console section "Activate bot" (Bot API or maxrubika SelfBot; direct route or phone/Termux Iran-IP route), SelfBot as backup of the main bot, second MEGA account for D1 + MEGA backups with automatic retention cycle, Vault channel kept only for backups (assumption, to confirm). Plan file in the Claude project: PHASE2_TERMUX_SELFBOT_BACKUP_2026-12-13.md. First step is P0: read-only inventory of all Rubika URLs and Termux tests.
- Next: owner confirms assumptions; then P0.

## 2026-12-12 — PR #329 closed by owner decision; YouTube live test recorded

- **PR #329:** [PR #329 — verified FFmpeg fallback for split YouTube streams](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/329) was closed without merge by owner decision. The root cause (FFmpeg not installed) was fixed by PR #330, so the fallback is not needed.
- **Owner-reported live test:** A ~1.16 GB 720p YouTube video (with sound) opened via the second-account MEGA link.
- **Owner-reported one-off failure:** Another 40-minute video (`KkolDM7emNo`) failed once in run `127` with the exact error `Failed to extract any player response`; run `128` succeeded. The cause is unknown. Take no action unless it repeats.
- **Next:** Step 3 — AI token protection. The plan has not yet been approved.

---

## 2026-12-12 — PR #330: ffmpeg install retry and verification

- **PR / merge:** [PR #330 — fix(workflows): fail clearly when ffmpeg install is unavailable](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/330) was squash-merged. PR head SHA: `980da13564ea4eb6047160f04d131bdb01e799bc`; merge commit SHA: `5ce7ab2b6324fabcc121630611cf297130391903`.
- PR #330 merged: the 'Install ffmpeg' step in media-download.yml and song-download.yml now retries install after a failed update, and fails with ffmpeg_missing if ffmpeg/ffprobe are absent. Cause: Actions run 48919352102 passed this step silently without ffmpeg. No limit changed. Next: repeat the big YouTube request in the group and read the 'Install ffmpeg' step log; PR #329 (ffmpeg merge fallback) is still open and needs its own review.

---

## 2026-12-12 — PR #328: second-account MEGA temporary links merged

- **PR / merge:** [PR #328](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/328) was squash-merged. PR head SHA: `ba0c93087de8ad162495cba3beb9e4902ca8bdd7`; merge commit SHA: `f009648bde0890ad2aaac12b6f6490b9cf3eebbb`.
- PR #328: downloader temp MEGA links now use only the second account (`MEGA_DL_EMAIL` / `MEGA_DL_PASSWORD`, no fallback to the Vault account); `ensure_folders()` creates `/Rubika-Agent/tmp-links` on a new account; no limit value changed; temp links created on the old account before the merge are not cleaned automatically and must be deleted by hand from its `tmp-links` folder.
- **Deploy Worker:** did not run; no files under `src/**` changed in PR #328, so a Worker deployment was not expected.
- **Next:** live test with a big file in the group, then Step 3 (AI token protection).

---

## 2026-12-12 — PR #327: بستن موارد audit و به‌روزرسانی LIMITS.md؛ squash merge و Deploy موفق

- **PR / merge:** [PR #327 — fix(download,art,docs): no resend after unknown send result, reply for expired-link notices, art owner-help cleanup, LIMITS.md](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/327) با روش **squash** ادغام شد. head دقیق PR: `3c543ef5abfa31659dc09a9f851f4a45f69dd469`؛ merge commit و SHA نهایی `rubika-agent/main`: `dcecfe1b4a644e3fa2e12539983056f1e592f1a7`. توضیحات PR به‌طور کامل به‌عنوان بدنهٔ commit حفظ شد؛ PR صریحاً ثبت کرده بود: **Combined PR because the owner explicitly asked for it.**
- **هفت check اصلی روی head دقیق PR:** هر هفت مورد **success** شدند: [checks](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875821864/job/150304120015)، [brain-tests](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875822003/job/150304120607)، [console-browser-smoke](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875822032/job/150304120353)، [CodeQL](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/150304492816)، [Analyze (actions)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875816562/job/150304108775)، [Analyze (javascript-typescript)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875816562/job/150304108694)، [Analyze (python)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48875816562/job/150304108921). هر هفت check روی SHA دقیق `3c543ef5abfa31659dc09a9f851f4a45f69dd469` کامل شدند.
- **تست‌های unit:** در workflow `checks`: `Ran 1074 tests in 24.135s` و `OK (skipped=1)`. تست Node مالک و هر دو تست جدید media-download موفق شدند؛ دسته‌های تست دیگر با نتایج ۱۷، ۳۳، ۴ (یک skipped) و ۸ نیز موفق شدند. هشدارهای غیرمسدودکننده شامل ResourceWarning در helper تست قدیمی، deprecationهای Node برای `punycode` و `url.parse()` و هشدار مهاجرت GitHub Actions به Node.js 24 بودند؛ هیچ check اصلی شکست نخورد.
- **Deploy Cloudflare Worker:** اجرای خودکار [Deploy Cloudflare Worker #48877551177](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48877551177) روی merge SHA دقیق `dcecfe1b4a644e3fa2e12539983056f1e592f1a7` با نتیجهٔ نهایی **completed / success** تمام شد. مراحل `Validate Cloudflare API token` و `Deploy Worker` و cleanupهای پایانی همگی موفق بودند. هیچ workflowای دستی dispatch یا rerun نشد.
- **Audit D:** پس از timeout یا خطای شبکه در `sendFile`، job به `uncertain` می‌رود و ladder متوقف می‌شود؛ resend و لینک MEGA انجام نمی‌شود. فقط رد صریح Rubika از نوع `RuntimeError` قابل retry است.
- **Audit F:** پیام‌های link-expired و `link_failed` وقتی job پیام status ندارد، به پیام اصلی درخواست reply می‌دهند.
- **Audit E:** تابع مردهٔ `notifyOwnerRequest` حذف شد. فرمان `/دسترسی N` بدون target اکنون پاسخ «با @یوزرنیم یا #شماره مشخص کن.» می‌دهد و `OWNER_HELP` به‌روزرسانی شد.
- **Audit H:** متن `OWNER_HELP` اکنون Instagram/TikTok/YouTube را می‌گوید. README نیز تصریح می‌کند پردازشگر صف روزانه سقف روزانه ندارد.
- **LIMITS.md:** ردیف `WINDOW_MS` به‌روزرسانی شد؛ مسیر ویدیوی همراه آهنگ با `//` و زمان کل حدود **۶ دقیقه**، با kindهای `songvideo` و `songvideoq` مستند شد؛ بخش محدودیت‌های جدید art نیز اضافه شد. **هیچ مقدار محدودیتی تغییر نکرد**؛ فقط رفتار و مقادیر موجود مستند شدند.
- **Audit G:** دیگر موضوعیت ندارد؛ هیچ fallback خاموشِ کاهش کیفیتی باقی نمانده است.
- **وضعیت نهایی Audit:** موارد **A تا J** همگی بسته‌اند: **A** در PR #325؛ **B** در PR #326؛ **C و I** در PR #323؛ **J** در PR #324؛ **D، E، F و H** در PR #327؛ **G** دیگر قابل‌اعمال نیست.
- **گام بعدی:** Step 2 — افزودن حساب دوم MEGA برای downloader. پیش از هر تغییری، مالک باید نام secretها را تأیید کند؛ نام‌های پیشنهادی `MEGA_DL_EMAIL` و `MEGA_DL_PASSWORD` هستند. در این PR هیچ secret یا مقداری تغییر نکرد.
- **مرز تغییرات:** هیچ مقدار محدودیت، secret، gate، کانال مقصد، group ID یا `wrangler.jsonc` تغییر نکرد.

---

## 2026-12-11 — PR #326: جایگزینی سؤال pending و پرسش کیفیت ویدیوی همراه YouTube Shorts؛ squash merge و Deploy موفق

- **PR / merge:** [PR #326 — feat(download,song): replaced-question notice and quality question after yes on YouTube Shorts](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/326) با روش **squash** ادغام شد. head نهایی PR: `73de3b7f20fbdb21dbf4199fd4f20d15a085ea24`؛ merge commit و SHA نهایی `rubika-agent/main`: `69d42aa0d3dc5de1be95045a9858523f8631cb2b`.
- **هفت check اصلی روی head دقیق PR:** هر هفت مورد **success** شدند: [checks](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800468871/job/150036797074)، [brain-tests](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800468955/job/150036797286)، [console-browser-smoke](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800468888/job/150036796281)، [CodeQL](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/150037166444)، و سه مورد [Analyze (actions)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800465810/job/150036796895)، [Analyze (javascript-typescript)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800465810/job/150036796926)، [Analyze (python)](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48800465810/job/150036796324).
- **تست‌های unit:** در workflow `checks`: `Ran 1071 tests in 21.146s` و `OK (skipped=1)`. تست‌های subtitle tools (۱۷)، Mob X subtitle pipeline (۳۳)، audio decode (۴ مورد، ۱ skipped)، speech gate (۸)، Cloudflare Worker unit tests و self-test نیز موفق شدند.
- **Deploy Cloudflare Worker:** اجرای خودکار [Deploy Cloudflare Worker #48870006251](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48870006251) روی merge SHA دقیق `69d42aa0d3dc5de1be95045a9858523f8631cb2b` با نتیجهٔ **success** کامل شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **Audit item B:** بسته شد. `savePending` اکنون ردیف قبلی عضو را با کلید `(chat_id, sender)` حذف می‌کند و پیام سؤال قبلی را با متن «↪️ این سؤال با درخواست جدیدت جایگزین شد.» ویرایش می‌کند؛ سپس ردیف سؤال جدید را درج می‌کند. هیچ تغییر schema انجام نشد.
- **قابلیت جدید آهنگ/ویدیو:** پس از پاسخ «بله» به درخواست `//` برای YouTube Shorts، همان پیام سؤال به پرسش کیفیت `۳۶۰/۴۸۰/۷۲۰` تبدیل می‌شود. نوع pending جدید `songvideoq` است و آهنگ و ویدیو فقط پس از پاسخ کیفیت شروع می‌شوند؛ Instagram و TikTok تغییر نکردند.
- **محدودیت زمان پاسخ:** این مسیر می‌تواند در مجموع حدود **۶ دقیقه** طول بکشد، چون دو پنجرهٔ جداگانهٔ پاسخ ۳ دقیقه‌ای دارد (ابتدا بله/نه، سپس انتخاب کیفیت). پنجرهٔ هر سؤال همچنان ۳ دقیقه است.
- **یادداشت LIMITS.md:** هنوز باید محدودیت این مسیرِ دو مرحله‌ای/حداکثر حدود ۶ دقیقه و یادداشت قدیمی `WINDOW_MS` در یک PR بعدی ثبت/اصلاح شوند؛ در این PR تغییر نکردند.
- **Audit:** مورد **B** بسته شد؛ موارد باز باقی‌مانده: **D، E، F، G، H**.
- **مرز عملیات:** هیچ gate، secret، کانال مقصد، group ID یا `wrangler.jsonc` تغییر نکرد. Deploy فقط با trigger خودکار push انجام شد؛ هیچ workflowای دستی dispatch یا rerun نشد.

---
## 2026-12-11 — PR #325: شمارش jobهای sending و تعیین تکلیف ارسال‌های متوقف‌شده؛ squash merge و Deploy موفق

- **PR / merge:** [PR #325 — fix(download): count 'sending' jobs as active and settle stuck sending jobs from the cron](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/325) با روش **squash** ادغام شد. head نهایی PR: `dfe46ca05eb8b3faf26bc9df8c43c8dba3144225`؛ merge commit و SHA نهایی `rubika-agent/main`: `82c3d2c7f229763df281bc78d4c2b834226ed3d0`.
- **Checkها:** هر ۷ check اصلی روی head دقیق بالا موفق شدند: `checks`، `brain-tests`، `console-browser-smoke`، CodeQL و سه مورد Analyze (python / actions / javascript-typescript).
- **تست‌های unit:** در check اصلی `checks`، نتیجهٔ دقیق `Ran 1071 tests in 20.060s` و `OK (skipped=1)` ثبت شد. تست‌های اضافهٔ subtitle tools (۱۷)، subtitle pipeline (۳۳)، audio decode (۴ مورد، ۱ skipped) و speech gate (۸) نیز موفق شدند؛ تست‌های Worker و self-test هم موفق شدند.
- **Deploy Cloudflare Worker:** اجرای خودکار [Deploy Cloudflare Worker #48749375697](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48749375697) روی merge SHA دقیق بالا با نتیجهٔ **success** کامل شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **رفتار دانلودر:** وضعیت `sending` اکنون با ثابت مشترک `ACTIVE_JOB_SQL` در تشخیص duplicate، سقف حداکثر **۳ job فعال** و شمارش فرمان `/دانلود وضعیت` لحاظ می‌شود. پنجرهٔ `sending` برابر **۹۰ دقیقه** (`SENDING_WINDOW_MS`) است، نه ۳۰ دقیقه. تابع `settleStuckSending` هم از `/api/dl/next` و هم از Worker cron اجرا می‌شود؛ jobهای متوقف‌شده را به `uncertain` تبدیل می‌کند و هرگز خودکار دوباره نمی‌فرستد. دو fixture قدیمی تست از **۳۱** به **۹۱ دقیقه** تغییر کردند.
- **یادداشت LIMITS.md:** ردیف `WINDOW_MS` هنوز عبارت «رفتارهای صف/ارسال وابسته به آن» را دارد؛ این توصیف دیگر دقیق نیست و باید در PR بعدی اصلاح شود.
- **Audit:** مورد **A** انجام شد؛ موارد باز باقی‌مانده: **B، D، E، F، G، H**. موارد **C** و **I** در PR #323 بسته شدند و مورد **J** در PR #324 بسته شد.
- **مرز تغییرات:** هیچ gate، secret، کانال مقصد، group ID یا `wrangler.jsonc` تغییر نکرد. Deploy فقط با trigger خودکار push انجام شد؛ هیچ workflowای دستی dispatch یا rerun نشد.

---

## 2026-12-11 — PR #324: پاک‌سازی زمان‌بندی‌شدهٔ dl_cache و song_cache؛ squash merge و Deploy موفق

- **PR / merge:** [PR #324 — feat(cache): 60-day cleanup for dl_cache and song_cache + one-time purge of old YouTube cache](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/324) با روش **squash** ادغام شد. head نهایی PR: `586a17074547a6bdb89719c5c4be98c47105841d`؛ merge commit و SHA نهایی `rubika-agent/main`: `538ae2c65033e5cc5e810a9f6e46fba839573ebb`.
- **Checkها:** هر ۷ check روی head دقیق PR موفق شدند: `checks`، `brain-tests`، `console-browser-smoke`، CodeQL و سه مورد Analyze (python / actions / javascript-typescript).
- **تست‌های unit:** در check اصلی `checks`، نتیجهٔ دقیق `Ran 1071 tests in 19.301s` و `OK (skipped=1)` ثبت شد.
- **Deploy Cloudflare Worker:** اجرای خودکار [Deploy Cloudflare Worker #48744401880](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48744401880) روی merge SHA دقیق بالا با نتیجهٔ **success** کامل شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **رفتار کش:** Worker cron ردیف‌های `dl_cache` و `song_cache` قدیمی‌تر از **۶۰ روز** را حذف می‌کند؛ حداکثر **۵۰۰ ردیف برای هر حذف** و حداکثر **۱۵۰۰ ردیف در هر اجرا**، با اجرای حداکثر یک بار در هر ساعت. پاک‌سازی یک‌باره، ردیف‌های `dl_cache` با کلید `yt:` و `created_at` پیش از `2026-12-11T01:30:00Z` را حذف می‌کند و اتمام آن با پرچم `dl_cache_yt_purged_v1` در `panel_state` ثبت می‌شود. ایندکس‌های جدید: `idx_dl_cache_created` و `song_cache_created`.
- **Audit:** مورد **J** انجام شد؛ موارد باز باقی‌مانده: **A، B، D، E، F، G، H**.
- **مرز تغییرات:** هیچ gate، secret، کانال مقصد، group ID یا `wrangler.jsonc` تغییر نکرد. Deploy فقط از trigger خودکار push انجام شد؛ هیچ workflowای دستی dispatch یا rerun نشد.

---

## 2026-12-11 — PR #323: محدودسازی لینک‌های آهنگ به YouTube Shorts؛ squash merge و Deploy موفق

- **PR / merge:** [PR #323 — feat(song): allow only YouTube Shorts for //, fix daily count](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/323) با روش **squash** ادغام شد. head نهایی PR: `290679be1674a6699f502c1687737f97c009e31a`؛ merge commit و SHA نهایی `rubika-agent/main`: `a234bc600bfa648849540309b9163325edca5f33`.
- **Checkها:** هر ۷ check روی head دقیق PR موفق شدند: `checks`، `brain-tests`، `console-browser-smoke`، CodeQL و سه مورد Analyze (python / actions / javascript-typescript).
- **تست‌های unit:** در check اصلی `checks`، نتیجهٔ دقیق `Ran 1071 tests in 16.119s` و `OK (skipped=1)` ثبت شد.
- **Deploy Cloudflare Worker:** اجرای خودکار [Deploy Cloudflare Worker #48736845797](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48736845797) روی merge SHA دقیق بالا با نتیجهٔ **success** کامل شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **رفتار لینک آهنگ:** لینک‌های `//` اکنون فقط Instagram، TikTok و YouTube Shorts را می‌پذیرند؛ YouTube معمولی و `youtu.be` پیش از مصرف quota رد می‌شوند.
- **محاسبهٔ سقف روزانهٔ song:** بازهٔ «امروز» از نیمه‌شب UTC شروع می‌شود و فقط `dispatch_failed` از محاسبهٔ سقف روزانه مستثنا است. این تغییر بخش شمارش روزانه از audit item I را پوشش می‌دهد.
- **Audit item C:** به روش متفاوتی حل شد: Shorts مجاز است و سایر لینک‌های YouTube رد می‌شوند.
- **موارد باقی‌ماندهٔ audit:** A، B، D، E، F، G، H و J. پاک‌سازی `song_cache` همچنان باز است (مورد J).

---

## 2026-12-11 — PR #322: جلوگیری از ارسال ویدیوی بی‌صدای YouTube؛ squash merge و Deploy موفق

- **PR / merge:** [PR #322 — fix(download): prevent silent YouTube videos](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/322) با روش **squash** ادغام شد. head نهایی PR: `bd0d35ea0ad6b7902415f40f68f8e7ece4c427b6`؛ merge commit و SHA نهایی `rubika-agent/main`: `139615cfd2b62ff95a9c35dad0901ec9debaa75c`.
- **تغییرات:** workflow دانلود در `.github/workflows/media-download.yml` مرحلهٔ `Install ffmpeg` را برای در دسترس بودن `ffmpeg` و `ffprobe` نصب می‌کند. در `agent/source/media_download.py` فقط فایل نهایی انتخاب می‌شود: فایل ادغام‌شدهٔ `video.mp4` در اولویت است و streamهای جداگانهٔ `video.fNNN.*` پذیرفته نمی‌شوند؛ در صورت نبود فایل ادغام‌شده، یک خروجی تک‌فایلی نهایی قابل قبول است. `ffprobe` نوع streamها را می‌خواند؛ اگر URL یوتیوب باشد و probe با موفقیت انجام شود ولی stream صوتی وجود نداشته باشد، دانلود با کد خطای `no_audio` رد می‌شود. در صورت شکست/در دسترس نبودن `ffprobe`، نتیجه `unknown` ثبت و فایل مسدود نمی‌شود. متن خطای `no_audio` در `src/dl_api.js` اضافه شد.
- **تست‌ها:** تست‌های انتخاب فایل نهایی، رد streamهای جداگانه، probe صوتی YouTube، حفظ رفتار Instagram و حالت probe نامشخص اضافه شدند. helper تست موجود برای جداکردن mock اجرای yt-dlp از probe دوم اصلاح شد؛ هیچ assertion قدیمی حذف یا ضعیف نشد.
- **هفت check اصلی روی head دقیق PR `bd0d35ea0ad6b7902415f40f68f8e7ece4c427b6`:** `checks`، `brain-tests`، `console-browser-smoke`, CodeQL و سه job از Analyze همگی **success** شدند. تست‌های unit در `checks`: `Ran 1066 tests in 14.783s` و `OK (skipped=1)`.
- **Deploy Worker:** اجرای خودکار [Deploy Cloudflare Worker #48660635101](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48660635101) روی merge SHA دقیق بالا **success** شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **یادداشت باز:** Old YouTube entries in dl_cache (keys yt:...) may still return a silent video; needs a separate cleanup PR.
- **مرز عملیات:** workflow فایل دانلود دارای مرحلهٔ `Install ffmpeg` است. workflow «Media download» دستی dispatch یا rerun نشد. هیچ secret، variable، gate، کانال مقصد، group ID یا `wrangler.jsonc` تغییر نکرد.

---

## 2026-12-10 — PR #321: دانلودر MEGA تا ۳ گیگابایت؛ squash merge و deploy موفق

- **PR / merge:** [PR #321 — feat(download): ask before retrying YouTube above 3 GB](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/321) با روش **squash** ادغام شد. head نهایی PR: `2a7f0679a18b58d5fe7f87abef64931f56317f6c`؛ merge commit و SHA نهایی `rubika-agent/main`: `59612340d8db8bed19d6c17be96f70324fe09a31`.
- **تغییرات:** سقف لینک موقت MEGA به **۳ گیگابایت** رسید و timeoutهای دانلود/آپلود طولانی‌تر شدند؛ برای ویدیوی یوتیوبِ بیش از سقف، عضو گروه پیش از تلاش با کیفیت پایین‌تر سؤال **بله/نه** دریافت می‌کند؛ مهلت jobهای `queued` برابر **۳۰ دقیقه** و مهلت jobهای `running` برابر **۱۱۰ دقیقه از `claimed_at`** جدا شد؛ فایل `LIMITS.md` برای ثبت محدودیت‌ها، مقادیر پیش‌فرض و محل تغییر ساخته شد.
- **هفت check اصلی:** `checks`, `brain-tests`, `console-browser-smoke`, CodeQL و سه مورد Analyze (python/actions/javascript-typescript) همگی روی head دقیق PR **success** شدند.
- **Deploy:** اجرای خودکار [Deploy Cloudflare Worker #48638617024](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48638617024) روی `main` و دقیقاً merge SHA بالا **success** شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **کارهای باقی‌مانده:**
  1. **مورد A:** افزودن وضعیت `sending` به شمارش active و تشخیص duplicate/dedup.
  2. **مورد B:** رفع کلید مشترک جدول `dl_pending` بین سه نوع سؤال با namespace/key مستقل.
  3. افزودن محدودیت‌های آرت و آهنگ به `LIMITS.md` در یک PR جداگانه.
- **مرز عملیات:** هیچ secret، gate، `wrangler.jsonc` یا تنظیم workflow تغییر نکرد. PR پس از تأیید MERGE مالک squash-merge شد؛ deploy فقط از trigger خودکار push روی main اجرا شد.

---

## 2026-12-10 — PR #320: انقضای مطمئن پرسش‌های بی‌پاسخ

- **تشخیص مسیر زمان‌بندی:** Worker از `wrangler.jsonc` با cron برابر `*/30 * * * *` (هر ۳۰ دقیقه) فعال می‌شود. `base.scheduled()` در `src/index.js` فقط `runWorkflowCron(...)` را برمی‌گرداند؛ پرچم‌های dispatch آن، `finally` در `src/worker_entry.js` را مسدود نمی‌کنند و آن بلوک در هر tick تلاش می‌کند `expirePendingQuestions(env)` را اجرا کند. cronهای GitHub Actions، این تابع را صدا نمی‌زنند و جایگزین Worker cron نیستند.
- **تشخیص علت:** `takePendingAnswer()` قبلاً فقط ردیف‌های جوان‌تر از سه دقیقه را SELECT می‌کرد؛ پاسخ دیرهنگام اصلاً ردیفی نمی‌دید، پس سؤال ویرایش نمی‌شد و job ساخته نمی‌شد. Cron نیز فقط ده ردیف اول را ویرایش می‌کرد و نتیجهٔ `rb()` را بررسی نمی‌کرد. نام bindingها در کد هماهنگ بود: Rubika از `RUBIKA_TOKEN` و GitHub dispatch از `GITHUB_DISPATCH_TOKEN` استفاده می‌کنند. مقدار secret واقعی Worker بررسی یا تغییر داده نشد.
- **اصلاح:** شاخهٔ `fix/reliable-pending-question-expiry` از main با SHA `b0826931e9a5933f87d8f9137b1a26543852ab6d` ساخته شد. PR #320 در پنج فایل تغییر داشت: `src/dl_cron.js`, `src/dl_intake.js`, `src/song_intake.js`, `tests/dl_intake_check.mjs`, `tests/song_intake_check.mjs`. متن مشترک انقضا از ثابت `PENDING_EXPIRED_TEXT` می‌آید؛ پاسخ بعد از سه دقیقه ردیف دقیق خودش را مشروط حذف می‌کند، پیام سؤال را best-effort یک بار ویرایش می‌کند و `null` برمی‌گرداند. Cron همهٔ ردیف‌های منقضی را در مرز دقیق سه دقیقه حذف و تلاش می‌کند و خطای پاسخ Rubika را throw نمی‌کند؛ توکن خالی نیز در `rb()` بدون ارسال درخواست نامعتبر، نتیجهٔ ناموفق برمی‌گرداند. در ابتدای `askQuality` و `askVideoOrRun` هم پاک‌سازی best-effort اجرا می‌شود، پس سؤال‌های تازه منتظر cron بعدی نمی‌مانند.
- **Desk-check تست‌ها (بدون اجرای محلی):** پاسخ دیرهنگام بیش از سه دقیقه، ویرایش یک‌بارهٔ سؤال، حذف pending و نبودن job را assert می‌کند. تست cron دوازده سؤال قدیمی را پوشش می‌دهد تا محدودیت ده‌تایی قبلی آشکار شود؛ سؤال تازه باید دست‌نخورده بماند. تست خطای API Rubika تأیید می‌کند تابع throw نمی‌کند و ردیف پس از خطای ویرایش حذف‌شده می‌ماند. شناسه‌های سؤال از eventها/DB یا پاسخ mock خوانده می‌شوند؛ متن مورد انتظار از ثابت سورس می‌آید؛ fixtureهای D1 با reset و `ensureDlTables` آماده می‌شوند؛ هیچ تماس شبکه‌ای واقعی در تست‌های تازه اضافه نشده است.
- **PR / merge:** [PR #320 — fix: expire unanswered Rubika questions reliably](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/320) پس از موفقیت هر هفت check اصلی با روش **squash** ادغام شد. head شاخه `474f056fcd38d0ff662895691347a336181a6c92` بود؛ merge commit و SHA نهایی `rubika-agent/main` برابر `60d69f6c196a57661f68fad6bcc50592bb2ca528` است.
- **هفت check اصلی:** `brain-tests`, `checks`, `console-browser-smoke`, CodeQL و سه مورد `Analyze (python/actions/javascript-typescript)` همگی `success` شدند. CodeQL ابتدا `neutral` با پیام `2 configurations not found` بود؛ پس از بازخوانی به `success` با عنوان `No new alerts in code changed by this pull request` تغییر کرد.
- **Deploy:** اجرای push خودکار [Deploy Cloudflare Worker #48496029754](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48496029754) روی `main` و دقیقاً merge SHA بالا، با نتیجهٔ `success` کامل شد. هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق بودند.
- **محدودیت‌های عملیاتی:** تست‌ها به‌صورت محلی اجرا نشدند. هیچ workflow دستی اجرا یا rerun نشد؛ هیچ secret، variable، gate یا workflow config تغییر نکرد و هیچ پیام Rubika ارسال یا کانالی منتشر نشد. cron Worker بدون تغییر باقی ماند چون مسیر `finally` به انقضا می‌رسید.

---

## 2026-12-10 — PR #319: دانلود ویدیوهای بزرگ با لینک موقت MEGA؛ تست‌ها، merge و Deploy موفق

- **Branch / base / commits:** شاخهٔ تازهٔ `feat/dl-mega-link` از `rubika-agent/main` با SHA دقیق `a5a89692d233596342d1855390b3c288c8ef36ae` ساخته شد. commit پیاده‌سازی `9a6524c0dbf00feb0e0d817a72da3c45a753a837` بود. پس از desk-check تست‌ها، commit اصلاح تست‌ها `dd6ae11b37ea9cfb9d8e7323dec30ce1493cc2a6` روی همان شاخه ثبت شد.
- **PR / merge:** [PR #319 — feat(download): send oversized videos through temporary MEGA links](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/319) پس از موفقیت هر هفت check اصلی با روش **squash** ادغام شد. merge commit و SHA نهایی `rubika-agent/main` برابر `b0826931e9a5933f87d8f9137b1a26543852ab6d` است. PR بسته/merged و main پس از merge دقیقاً روی همین SHA بازخوانی شد.
- **رفتار پیاده‌سازی:** سقف پیش‌فرض ارسال مستقیم Rubika به ۴۰ MB تغییر کرد؛ فایل‌های بزرگ‌تر تا سقف لینک تنظیم‌شده (پیش‌فرض ۳۰۰ MB، حداکثر ۱۰۰۰ MB) از مسیر MEGA موقت می‌روند. برای خطای ارسال Rubika، نردبان original، retry، compressed و compressed retry پیش از MEGA اجرا می‌شود. Worker لینک عمومی را در گروه می‌فرستد، رکورد انقضا را در D1 نگه می‌دارد و cron خود Worker با فاصلهٔ حداقل ۱۰ دقیقه cleanup workflow را dispatch می‌کند. workflow پاک‌سازی فقط `workflow_dispatch` دارد و GitHub schedule ندارد.
- **Desk-check تست‌ها پیش از push (هیچ تستی به‌صورت محلی اجرا نشد):** همهٔ تست‌های افزوده/تغییریافتهٔ PR و helperهایشان از نظر عمر mock، fixtureهای D1، شناسه‌ها، متن‌ها و تماس‌های خارجی بازبینی شدند. اصلاحات در یک push تستی و فقط در سه فایل زیر بودند:
  1. `tests/test_media_download.py`: در `test_compression_failure_skips_to_mega_link` mock با نام `m_upload` نگه داشته شد و `call_count` پیش از خروج از `with` خوانده می‌شود؛ assertionهای mockهای upload/cleanup و ladder هم به داخل context مربوط منتقل شدند. helper مربوط به PhotoProcess، snapshot از `call_args_list` را پیش از پایان patch برمی‌گرداند تا تست‌ها به mock پس از unpatch وابسته نباشند.
  2. `tests/test_dl_link_cleanup.py`: assertionهای `ensure_megacmd`، `login`، `delete_if_present` و `logout` به داخل contextهای mock منتقل شدند؛ بررسی فایل `GITHUB_OUTPUT` و داده‌های ساده بیرون context باقی ماند.
  3. `tests/dl_api_check.mjs`: helper `addJob` شناسهٔ واقعی درج‌شده را برمی‌گرداند؛ تست‌های لینک/انقضا از شناسهٔ job و link واقعی DB و reply_mid خوانده‌شده از row استفاده می‌کنند. انتظار متن‌های `send_failed`، `too_large` و `EXPIRED_TEXT` از ثابت‌های واقعی `src/dl_api.js` خوانده می‌شود، نه از رشتهٔ تکراری در تست.
- **فایل‌های تستی که بررسی شدند اما نیاز به تغییر نداشتند:** `tests/test_dl_mega_link.py` و `tests/test_mega_storage.py` از FakeStorage/FakeRunner و `subprocess.CompletedProcess` با attributeهای لازم استفاده می‌کنند؛ هیچ MEGAcmd، curl، apt/sudo یا network واقعی اجرا نمی‌شود. تست‌های dispatch تابع `runDlLinkCleanupDispatch` در `tests/dl_api_check.mjs` قرار دارند. `tests/dl_intake_check.mjs` در diff این PR نبود و تغییر نکرد. در تست‌های این PR فراخوانی واقعی ffmpeg نیز انجام نمی‌شود؛ `compress_video` mock شده است.
- **Commit اصلاح تست و محدوده:** commit `dd6ae11b37ea9cfb9d8e7323dec30ce1493cc2a6` فقط این سه مسیر را تغییر داد: `tests/dl_api_check.mjs`، `tests/test_dl_link_cleanup.py` و `tests/test_media_download.py`. مقایسهٔ commit قبل/بعد، نبود هرگونه تغییر در `src/**` و `agent/**` را تأیید کرد. در کل PR دقیقاً ۱۵ فایل تغییر کرده‌اند؛ هیچ secret، repository variable یا gate ویرایش نشد.
- **هفت check اصلی روی head دقیق PR `dd6ae11b37ea9cfb9d8e7323dec30ce1493cc2a6` — همگی success:**
  - `checks` — **success**، [run #48492630600](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492630600). مرحلهٔ `Run unit tests` موفق شد.
  - `brain-tests` — **success**، [run #48492630624](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492630624).
  - `console-browser-smoke` — **success**، [run #48492630612](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492630612).
  - CodeQL — ابتدا `neutral` با عنوان `1 configuration not found` بود؛ پس از انتظار و بازخوانی **success** شد: `No new alerts in code changed by this pull request`، صفر annotation؛ [check #148967273551](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148967273551).
  - `Analyze (python)` — **success**، [job #148967015926](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492621297/job/148967015926).
  - `Analyze (actions)` — **success**، [job #148967015800](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492621297/job/148967015800).
  - `Analyze (javascript-typescript)` — **success**، [job #148967015349](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492621297/job/148967015349).
- **Deploy Worker پس از merge:** به‌علت تغییرات `src/**`، push خودکار [Deploy Cloudflare Worker run #48492896778](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48492896778) روی merge SHA `b0826931e9a5933f87d8f9137b1a26543852ab6d` اجرا و **success** شد؛ مراحل `Validate Cloudflare API token` و `Deploy Worker` هر دو موفق بودند.
- **مرز عملیات:** هیچ workflow دستی dispatch یا rerun نشد؛ cleanup workflow نیز اجرا نشد. هیچ secret، variable، gate یا مقدار تنظیماتی تغییر نکرد. هیچ پیام روبیکا، عملیات انتشار یا اقدامی روی MAIN انجام نشد.

---

## 2026-12-10 — PR #318: رفع آماده‌سازی DB تست‌ها، ادغام و Deploy موفق

- **وضعیت PR:** [PR #318 — feat(download): ask YouTube quality in group](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/318) روی شاخهٔ موجود `feat/yt-ask-quality`، پس از اصلاح تست‌ها و موفقیت هر هفت check اصلی با روش **squash** ادغام شد. PR بسته/merged است. head نهایی PR: `caafee02c098ac8543d2a03cfb833c4ed054d035`؛ merge commit و SHA نهایی `rubika-agent/main`: `a5a89692d233596342d1855390b3c288c8ef36ae`. شاخهٔ main پس از merge دقیقاً به همین SHA بازخوانی شد.
- **علت قطعی خطای تست و اصلاح محدود:** در `src/dl_intake.js` پرچم ماژولی `tablesReady` بین environmentهای in-memory به اشتراک گذاشته می‌شود. در نتیجه، محیط تازه ممکن بود با پرچم true وارد شود، در حالی که دیتابیس مستقل آن هنوز جدول‌های `dl_*` را نداشت. روی همان PR فقط دو فایل تست اصلاح شدند:
  1. `tests/dl_intake_check.mjs`: helper تستی `freshWithDlTables()` پس از ساخت هر environment تازه در تست‌های جدید، ابتدا `resetDlTablesFlagForTests()` و سپس `await ensureDlTables(env)` را اجرا می‌کند. تمام ۱۴ استفادهٔ جدید از `fresh()` به این helper منتقل شدند؛ مورد cooldown که پیش از ارسال درخواست مستقیماً در `dl_members` درج می‌کرد هم پوشش داده شد. assertion «نه» بدون pending دست‌نخورده ماند: خروجی false، تعداد `dl_jobs` برابر صفر و تعداد `dl_pending` برابر صفر.
  2. `tests/song_intake_check.mjs`: آماده‌سازی جدول‌های downloader از helper مشترک استفاده می‌کند و پیش از سناریوی «نه» بدون سؤال معلق نیز reset و ensure اجرا می‌شود؛ تست صریحاً صفر بودن `dl_jobs` و `dl_pending` را بررسی می‌کند.
- **Commit اصلاح تست:** `caafee02c098ac8543d2a03cfb833c4ed054d035` با پیام `test: initialize downloader tables in fresh test databases`، فرزند مستقیم head قبلی PR بود. diff این commit فقط دو فایل تست بالا را تغییر داد؛ هیچ فایل `src/**` یا `agent/**` در commit اصلاح تست تغییر نکرد. اسکن کاراکترهای کنترلی روی هر دو فایل بدون مورد غیرمجاز بود.
- **هفت check اصلی روی head دقیق PR — همگی success:**
  - `checks` — **success**، [run #48427212676](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48427212676). مرحلهٔ `Run unit tests` موفق شد؛ subtitle tools، artifactهای libass، Mob X، audio decode، speech gate، Cloudflare Worker unit tests و self-test نیز success شدند.
  - `brain-tests` — **success**، [run #48427212703](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48427212703).
  - `console-browser-smoke` — **success**، [run #48427212690](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48427212690).
  - CodeQL — ابتدا `neutral` با پیام `2 configurations not found` بود؛ پس از انتظار و بازخوانی، نتیجهٔ نهایی **success** شد: `No new alerts in code changed by this pull request`، صفر annotation؛ [check #148744230303](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148744230303).
  - `Analyze (actions)` — **success**، [check #148743895828](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148743895828).
  - `Analyze (javascript-typescript)` — **success**، [check #148743896314](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148743896314).
  - `Analyze (python)` — **success**، [check #148743896385](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148743896385).
- **Deploy Worker پس از merge:** به‌علت تغییرات `src/**` در خود PR، push خودکار به main، [Deploy Cloudflare Worker run #48427591547](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48427591547) را روی merge SHA `a5a89692d233596342d1855390b3c288c8ef36ae` اجرا کرد. نتیجهٔ job برابر **success** است؛ هر دو مرحلهٔ `Validate Cloudflare API token` و `Deploy Worker` موفق شدند.
- **مرز تغییرات و عملیات:** هیچ secret، repository variable، gate یا workflow فایلی تغییر نکرد. هیچ workflow دستی dispatch یا rerun نشد. اصلاح اضافه‌شده به PR فقط در دو فایل تست بود. هیچ پیام روبیکا، عملیات انتشار به کانال یا اقدام روی MAIN انجام نشد.

---

## 2026-12-09 — درخواست آهنگ همراه ویدیو؛ PR #317 ادغام و Deploy شد

- **Branch / base / head:** ابتدا `CENTER/CURRENT.md` خوانده شد. شاخهٔ تازهٔ `feat/song-with-video` از SHA دقیق `rubika-agent/main` یعنی `047c89db2a88c795217f10f725c13b2f6d2a1590` ساخته شد. commit شاخه `b230b71e413d31eeb1f46b3064ad73fddb95faee` بود.
- **PR / merge:** [PR #317 — feat(song): send linked video alongside song](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/317) پس از موفقیت همهٔ هفت بررسی اصلی با روش squash ادغام شد. merge commit برابر `ad3098f5f1b196a3528e7b4a22fd1a7b99ba0374` است. PR بسته/merged و `rubika-agent/main` پس از merge دقیقاً روی همین SHA بازخوانی شد.
- **تغییرات دقیق:** compare با مبنای دقیق، فقط سه مسیر زیر را تغییرکرده نشان داد:
  1. `src/dl_intake.js`: `processRequest` گزینهٔ `alongsideSong` می‌گیرد؛ پیام‌های رد/محدودیت downloader در این حالت خاموش‌اند؛ limiter معمول اینستاگرام/تیک‌تاک و refund آن برای درخواست همراه آهنگ رد می‌شوند، اما limiter مستقل YouTube با کلید `yt|<sender>` و فاصلهٔ ۳۰ دقیقه همچنان اعمال می‌شود. پیام وضعیت مخصوص و تابع exportشدهٔ `sendVideoAlongsideSong` اضافه شد.
  2. `src/song_intake.js`: درخواست لینک موفق `//`، بعد از dispatch آهنگ و نیز در song-cache hit، همان لینک canonical را به downloader می‌دهد. خطای downloader جداگانه گرفته می‌شود تا job آهنگ خراب نشود؛ درخواست‌های file mode (ریپلای به voice/video) و درخواست‌های ردشده به downloader نمی‌رسند.
  3. `tests/song_intake_check.mjs`: تست‌های همراه برای ساخت job آهنگ/ویدیو با URL و شناسهٔ پیام مشترک، bypass نشدن limiter مستقل YouTube، خاموش بودن پیام‌های downloader در refusal، عدم اثر روی file mode، ارسال هر دو فایل از cache و ایزوله ماندن خطای downloader اضافه شد. هیچ assertion قبلی حذف یا تضعیف نشد.
- **کنترل محدوده و کاراکترها:** compare با base دقیق، فقط همان سه فایل بالا را نشان داد؛ هیچ workflow فایلی تغییر نکرد. هر سه فایل از شاخه پس از commit دوباره خوانده شدند. اسکن فایل‌ها هیچ کاراکتر کنترلی غیر از LF و هیچ U+2028/U+2029 پیدا نکرد.
- **هفت بررسی اصلی روی head دقیق PR `b230b71e413d31eeb1f46b3064ad73fddb95faee` — همگی success:**
  - `checks` — **success**، [run #48364426307](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48364426307). اجرای unit tests، subtitle tools، Mob X subtitle، audio decode، speech gate، Cloudflare Worker unit tests و self-test موفق شد.
  - `brain-tests` — **success**، [run #48364426379](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48364426379).
  - `console-browser-smoke` — **success**، [run #48364426428](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48364426428).
  - CodeQL — ابتدا `queued` بود؛ نتیجهٔ نهایی **success** شد: `No new alerts in code changed by this pull request`، صفر annotation؛ [check #148519825775](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148519825775).
  - `Analyze (actions)`، `Analyze (python)` و `Analyze (javascript-typescript)` — هر سه **success** در [workflow run #48364414147](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48364414147).
- **Deploy Worker:** به علت تغییر `src/**`، اجرای خودکار push فعال شد و [Deploy Cloudflare Worker run #48365027456](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48365027456) روی merge SHA `ad3098f5f1b196a3528e7b4a22fd1a7b99ba0374` با نتیجهٔ **success** پایان یافت. مرحلهٔ اعتبارسنجی Cloudflare API token و مرحلهٔ Deploy Worker هر دو موفق بودند. Workflow دستی dispatch یا rerun نشد.
- **مرز تنظیمات:** هیچ workflow file، secret، repository variable یا gate تغییر نکرد. هیچ پیام روبیکا، عملیات انتشار یا اقدام روی کانال انجام نشد.

---

## 2026-12-09 — YouTube downloader Stage 2a؛ کیفیت انتخابی و محدودیت جداگانه ادغام و Deploy شد

- **Branch / base / head:** ابتدا `CENTER/CURRENT.md` خوانده شد. شاخهٔ تازهٔ `feat/yt-quality` از SHA دقیق `rubika-agent/main` یعنی `8397b512fd979638b286070b5b8c77314672cd86` ساخته شد. commit نهایی شاخه `0769efe18f49b965a1437b675d132bd58416d569` بود.
- **PR / merge:** [PR #316 — feat(download): add selectable YouTube qualities](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/316) پس از موفقیت همهٔ هفت بررسی اصلی با روش squash ادغام شد. merge commit برابر `189ff5d586803f9b724f62782b722c49fc0e7ed2` است. PR بسته/merged و `rubika-agent/main` پس از merge دقیقاً روی همین SHA بازخوانی شد.
- **تغییرات دقیق:** compare با مبنای دقیق، فقط ۹ مسیر زیر را تغییرکرده نشان داد:
  1. `src/dl_links.js`: کیفیت YouTube از متن پس از لینک خوانده می‌شود؛ پیش‌فرض 480، مقادیر مجاز 360/480/720، پشتیبانی از پسوند `p` و ارقام فارسی/عربی؛ مقدار دیگر با reason برابر `bad_quality` رد می‌شود. Instagram و TikTok فیلد quality دریافت نمی‌کنند.
  2. `src/dl_intake.js`: کیفیت در کلید صف/کش به صورت `yt:<id>:<quality>` وارد می‌شود؛ limiter مستقل YouTube با کلید کاربر `yt|<sender>` و فاصلهٔ ۳۰ دقیقه اضافه شد. limiter اینستاگرام/تیک‌تاک ۱۰ دقیقه ماند؛ cache lookup، cache delete، duplicate check و insert از همان `jobKey` استفاده می‌کنند. متن unsupported_platform، خطای کیفیت نامعتبر و status text نیز به‌روزرسانی شد.
  3. `src/dl_api.js`: فیلد platform به RETURNING خطای failed اضافه شد و refund فقط شمارندهٔ مربوط به همان پلتفرم را reset می‌کند؛ برای YouTube فقط `yt|<sender>` reset می‌شود.
  4. `agent/source/media_download.py`: `YT_KEY_RE`، `yt_quality` و `yt_format` اضافه شدند؛ `download` کیفیت را به‌عنوان آرگومان چهارم اختیاری می‌گیرد؛ فرمت انتخابی با کیفیت هماهنگ است؛ metadata انتخاب فرمت از `fmt.txt` خوانده و به‌صورت محدود log می‌شود. هنگام `too_large` برای YouTube، fallback فقط یک مرحله است: 720→480 یا 480→360؛ برای 360 retry انجام نمی‌شود.
  5. `tests/test_dl_links.py`: کیفیت 720، پیش‌فرض 480، 720p، ارقام فارسی، رد 1080 و بی‌تأثیر بودن عدد روی Instagram/TikTok پوشش داده شد.
  6. `tests/dl_intake_check.mjs`: تست کلید job/cache، limiter مجزای ۳۰ دقیقه‌ای، ادامهٔ مجاز Instagram بلافاصله پس از YouTube، exemption مالک و پیام کیفیت نامعتبر اضافه شد.
  7. `tests/dl_api_check.mjs`: تست حفظ کلید کیفیت‌دار در cache و reset فقط شمارندهٔ YouTube برای failed اضافه شد.
  8. `tests/test_media_download.py`: چهار fake downloader موجود فقط امضای خود را برای آرگومان اختیاری quality سازگار کردند؛ assertionهای قبلی تغییر نکردند.
  9. `tests/test_media_download_youtube.py`: تست helperهای کیفیت و fallback ladder اضافه شد.
- **بررسی تست‌های قدیمی:** در `tests/dl_intake_check.mjs`، assertion قدیمی متن `unsupported_platform` در بخش caseهای 10–11 که regex ناقص `/فقط لینک اینستاگرام/` داشت، به regex متن کامل جدید `/❌ فقط لینک اینستاگرام، تیک‌تاک و یوتیوب پشتیبانی می‌شود\./` تغییر یافت. جست‌وجو در تست‌های موجود assertionی برای `YT_FORMAT` پیدا نکرد؛ هیچ assertion دیگری تضعیف یا حذف نشد.
- **کنترل محدوده و کاراکترها:** تمام ۹ فایل از شاخه پس از commit دوباره خوانده شدند. compare فقط همین ۹ مسیر را نشان داد و هیچ workflow فایلی تغییر نکرد. اسکن هر ۹ فایل هیچ کاراکتر زیر U+0020 به‌جز LF و هیچ U+2028/U+2029 پیدا نکرد.
- **هفت بررسی اصلی روی head دقیق PR — همگی success:**
  - `checks` — **success**، [run #48296639872](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48296639872). Unit tests: `Ran 1029 tests in 18.696s` و `OK (skipped=1)`. لاگ، `test_links ... ok`، `test_node_checks` برای dl_api و dl_intake، `test_process_fallback_ladder ... ok` و `test_quality_helpers ... ok` را صریحاً ثبت کرده است.
  - `brain-tests` — **success**، [run #48296639969](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48296639969).
  - `console-browser-smoke` — **success**، [run #48296639840](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48296639840).
  - CodeQL — ابتدا **neutral** با عنوان `1 configuration not found` بود؛ پس از انتظار و بازخوانی نتیجهٔ نهایی **success** شد: `No new alerts in code changed by this pull request`، صفر annotation؛ [check #148278006894](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148278006894).
  - `Analyze (actions)`، `Analyze (python)` و `Analyze (javascript-typescript)` — هر سه **success** در [workflow run #48296636866](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48296636866). شناسه‌ها: `148277692422`، `148277692950` و `148277692991`.
- **Deploy Worker:** به علت تغییر `src/**`، اجرای خودکار push فعال شد و [Deploy Cloudflare Worker run #48296943790](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48296943790) روی merge SHA `189ff5d586803f9b724f62782b722c49fc0e7ed2` با نتیجهٔ **success** پایان یافت. مرحلهٔ اعتبارسنجی Cloudflare API token و مرحلهٔ Deploy Worker هر دو موفق بودند. Workflow دستی dispatch یا rerun نشد.
- **مرز تنظیمات:** هیچ workflow file، secret، repository variable یا gate تغییر نکرد. هیچ پیام روبیکا، عملیات انتشار یا اقدام روی کانال انجام نشد.

---

## 2026-12-09 — افزودن پشتیبانی دانلود YouTube، PR #315 با موفقیت squash-merge شد

- **شاخه و مبنا:** ابتدا `CENTER/CURRENT.md` خوانده شد. شاخهٔ تازهٔ `feat/yt-downloader-1` از SHA دقیق `rubika-agent/main` یعنی `f3b3c67547a188f8c4ee8e5699c6440a0a8b289e` ساخته شد. شاخه یک commit جلوتر از مبنا و صفر commit عقب‌تر بود.
- **Commit و PR:** commit شاخه `27afeb72722a27b69896419d93db96cc99e65033` با پیام `feat(download): add YouTube media support` ساخته شد. [PR #315](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/315) با squash ادغام شد. merge commit برابر `8397b512fd979638b286070b5b8c77314672cd86` است؛ PR بسته/merged و `rubika-agent/main` پس از merge دقیقاً روی همین SHA بازخوانی شد.
- **تغییرات دقیق:** فقط پنج مسیر تغییر کردند:
  1. `src/dl_links.js`: میزبان‌ها و شناسهٔ ۱۱ کاراکتری YouTube اضافه شد؛ مسیرهای watch، youtu.be، shorts، embed، live و v پشتیبانی می‌شوند و کلید `yt:` ساخته می‌شود.
  2. `agent/source/media_download.py`: دامنه‌های YouTube به allowlist اضافه شد؛ `DEFAULT_FORMAT` و `YT_FORMAT`، تابع `is_youtube`، انتخاب فرمت مخصوص YouTube، Node JS runtime، کوکی اختیاری `YT_COOKIES` با مجوز فایل 0600، کلید `yt:` و جلوگیری از هدایت خطای YouTube به مسیر عکس‌ها اضافه شدند.
  3. `.github/workflows/media-download.yml`: ورودی محیطی `YT_COOKIES: ${{ secrets.YT_COOKIES }}` و نصب `"yt-dlp[default]"` اضافه شد. هیچ secret جدیدی ایجاد یا مقداردهی نشد.
  4. `tests/test_media_download_youtube.py`: تست `test_hosts_and_keys` با import header و sys.path هم‌سبک `tests/test_song_download.py` ایجاد شد.
  5. `tests/test_dl_links.py`: فقط URL مورد قدیمی YouTube که انتظار `unsupported_platform` داشت، به Facebook تغییر کرد؛ انتظار همان ماند و هیچ تست دیگری تضعیف یا تغییر نکرد.
- **بررسی کد Worker پیش از commit (فقط خواندنی):**
  - `src/dl_intake.js`: متن `unsupported_platform` هنوز می‌گوید فقط Instagram و TikTok پشتیبانی می‌شوند؛ متن از نظر فهرست پلتفرم‌ها قدیمی است، اما لینک معتبر YouTube توسط parser قبول می‌شود و به این پیام نمی‌رسد. بنابراین این فایل تغییر نکرد.
  - `src/dl_api.js`: `KEY_RE` هنوز فقط `ig:` و `tt:` را برای `resolved_key` اضافی قبول می‌کند؛ با این حال کلید پایهٔ صف، یعنی `row.key` با پیشوند `yt:`، از ابتدا وارد مجموعهٔ cache می‌شود و به‌تنهایی حذف یا رد نمی‌شود. متن `login_required` هم Instagram را نام می‌برد و ممکن است برای خطای ورود YouTube گمراه‌کننده باشد، اما باعث رد لینک معتبر نمی‌شود. این فایل نیز تغییر نکرد.
- **کنترل محدوده و کاراکترها:** compare با مبنای دقیق، فقط همان پنج فایل بالا را نشان داد. تمام پنج فایل از شاخه پس از commit دوباره خوانده شدند. اسکن هر فایل هیچ کاراکتر زیر U+0020 به‌جز LF و هیچ U+2028/U+2029 پیدا نکرد.
- **هفت بررسی اصلی روی head دقیق PR — همگی success:**
  - `checks` — **success**، [run #48292417930](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48292417930). تست جدید `test_hosts_and_keys ... ok` ثبت شد؛ unit tests شامل `Ran 1027 tests` و `OK (skipped=1)` بود. بقیهٔ مرحله‌های workflow نیز موفق شدند؛ live Worker smoke و credential verification طبق workflow با وضعیت skipped اجرا نشدند.
  - `brain-tests` — **success**، [run #48292417719](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48292417719).
  - `console-browser-smoke` — **success**، [run #48292417821](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48292417821).
  - CodeQL — ابتدا **neutral** با عنوان `2 configurations not found` بود؛ پس از انتظار و بازخوانی نتیجهٔ نهایی **success** شد: `No new alerts in code changed by this pull request`، صفر annotation؛ [check #148263429987](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148263429987).
  - `Analyze (actions)`، `Analyze (python)` و `Analyze (javascript-typescript)` — هر سه **success** در [workflow run #48292413018](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48292413018). شناسه‌ها: `148263035190`، `148263035812` و `148263035639`.
- **فراخوان‌های خارجی:** DeepSource و Cloudflare Workers and Pages در آخرین بررسی هر دو `queued` و دارای صفر check run بودند؛ هیچ alert یا failureای در دادهٔ قابل مشاهده نبود. این دو مورد جزو هفت بررسی اصلی success‌شده حساب نشده‌اند.
- **Deploy Worker:** به علت تغییر `src/dl_links.js`، اجرای خودکار push فعال شد و [Deploy Cloudflare Worker run #48292793521](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48292793521) روی merge SHA `8397b512fd979638b286070b5b8c77314672cd86` با نتیجهٔ **success** پایان یافت. مرحلهٔ اعتبارسنجی Cloudflare API token و مرحلهٔ Deploy Worker هر دو موفق بودند.
- **مرز تنظیمات و اجرا:** هیچ workflowای دستی dispatch یا rerun نشد؛ هیچ secret، repository variable، gate یا تنظیم Worker تغییر نکرد. هیچ پیام روبیکا، عملیات انتشار یا اقدام روی کانال انجام نشد.

---

## 2026-12-09 — Song candidate seconds diagnostics PR #314 squash-merged

- **Branch / base / head:** Read CENTER/CURRENT.md first. Created feat/song-secs from the exact rubika-agent/main SHA b86897f1eeb85f417634b9c2d5acc7545548c282. Final PR head: d04521c6b339b4622ef36d2515190d3961581777.
- **Exact requested edits:** Applied all three exact-text edits only. Added _secs(e) immediately before _why; added the song_diag duration-seconds line inside the rejection-reason loop; added test_secs immediately before the untouched test_strip_brackets. The new helper returns int(float(duration)) or 0 for invalid values. No existing test was edited or weakened.
- **Scope / source verification:** Compared against the exact base SHA: exactly two paths changed — agent/source/song_finder.py (+8, -0) and tests/test_song_finder.py (+5, -0). Branch was two commits ahead, zero behind. Re-read both files from feat/song-secs; requested additions and all three assertions were present. Character scan found no code point below U+0020 except LF, and no U+2028/U+2029.
- **PR / merge:** [PR #314 — feat(song): include candidate seconds in diagnostics](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/314) was squash-merged after all seven core checks on exact head d04521c6b339b4622ef36d2515190d3961581777 completed success. PR is closed/merged. Merge commit: 3700a370218b0589de3e79752c2d5ecc6966e13f; rubika-agent/main was re-read at the exact same SHA.
- **Seven core checks on exact PR head — all success:**
  - checks — success, [run #48275179774](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48275179774). The new test test_secs explicitly reported ok; the main unit-test batch reported Ran 1026 tests in 23.581s. The complete workflow succeeded.
  - brain-tests — success, [run #48275179799](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48275179799).
  - console-browser-smoke — success, [run #48275179780](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48275179780).
  - CodeQL — initially neutral (1 configuration not found); after waiting and re-reading, final status was success, title No new alerts in code changed by this pull request, 0 annotations; [check #148203351627](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148203351627).
  - Analyze (actions), Analyze (python), and Analyze (javascript-typescript) — all success in [workflow run #48275175476](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48275175476). Job IDs: 148202959667, 148202960211, and 148202960132, respectively.
- **External check suites:** DeepSource — queued, 0 check runs, no alert/finding visible in the inspected data. Cloudflare Workers and Pages — queued, 0 check runs. Neither is counted as a passed core check.
- **Deploy Worker:** Not needed and not run. The squash-merge changes only the two Python paths above. Re-read .github/workflows/deploy-worker.yml: its push path filter covers only src/**, wrangler.jsonc, and .github/workflows/deploy-worker.yml. No push-triggered workflow run was returned for the merge SHA, and no Deploy Worker run appeared.
- **Settings / workflow boundary:** No workflow was manually dispatched or rerun; no secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-09 — Song duration PR #313 squash-merged

- **Branch / base / head:** Read \`CENTER/CURRENT.md\` before starting. Created new branch \`feat/song-duration\` from the exact \`rubika-agent/main\` SHA \`703b00bb5f10022643b0ee4e3f112c5bc9335006\`. Final PR head: \`ec038bfe845c5c5dfb69bb4bae2cd52e892ac45f\`.
- **Exact requested edits:** Applied all nine exact-text edits. \`agent/source/song_finder.py\` now carries Deezer \`duration\` through \`_canon\`, validates it in \`_want\` (30–1200 seconds), derives the selection window in \`_dur_window\`, uses that window in \`_rank\` and \`_why\`, retries with the legacy 90–900 second window if the duration-constrained ranking returns no candidates, and passes \`want\` through the diagnostic state. Added \`test_duration_window_follows_deezer_length\` immediately before the untouched \`test_youtube_uses_node_runtime\`. No existing test was edited or weakened.
- **Scope / source verification:** Compared against the exact base SHA: exactly two paths changed — \`agent/source/song_finder.py\` (+27, -8) and \`tests/test_song_finder.py\` (+7, -0). Branch was two commits ahead, zero behind. Re-read both files from \`feat/song-duration\`; all requested additions were present. Character scan found no code point below U+0020 except LF, and no U+2028/U+2029.
- **PR / merge:** [PR #313 — feat(song): rank candidates using canonical duration](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/313) was squash-merged after all seven core checks on exact head \`ec038bfe845c5c5dfb69bb4bae2cd52e892ac45f\` completed **success**. PR is closed/merged. Merge commit: \`b86897f1eeb85f417634b9c2d5acc7545548c282\`; \`rubika-agent/main\` was re-read at the exact same SHA.
- **Seven core checks on exact PR head — all success:**
  - \`checks\` — **success**, [run #48272454459](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48272454459). The new test \`test_duration_window_follows_deezer_length\` explicitly reported \`ok\`; the main unit-test batch reported \`Ran 1025 tests in 23.504s\`. The complete workflow succeeded.
  - \`brain-tests\` — **success**, [run #48272454251](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48272454251).
  - \`console-browser-smoke\` — **success**, [run #48272454454](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48272454454).
  - CodeQL — initially **neutral** (\`2 configurations not found\`); after waiting and re-reading, final status was **success**, title \`No new alerts in code changed by this pull request\`, 0 annotations; [check #148193784690](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148193784690).
  - \`Analyze (actions)\`, \`Analyze (python)\`, and \`Analyze (javascript-typescript)\` — all **success** in [workflow run #48272449244](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48272449244). Job IDs: \`148193506324\`, \`148193506340\`, and \`148193505909\`, respectively.
- **External check suites:** DeepSource — **queued**, 0 check runs, no alert reported in the available data. Cloudflare Workers and Pages — **queued**, 0 check runs. Neither is counted as a passed core check.
- **Deploy Worker:** **Not needed and not run.** The squash-merge changes only the two Python paths above. Re-read \`.github/workflows/deploy-worker.yml\`: its push path filter covers only \`src/**\`, \`wrangler.jsonc\`, and \`.github/workflows/deploy-worker.yml\`. The push-triggered workflow runs observed on merge SHA \`b86897f1eeb85f417634b9c2d5acc7545548c282\` were Cloud bootstrap checks and Console Playwright smoke; no Deploy Worker run appeared.
- **Settings / workflow boundary:** No workflow was manually dispatched or rerun; no secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated. Local clone/test execution was unavailable because the runtime could not resolve \`github.com\`; the automatic PR CI test run verified the new regression test and full suite.

---

## 2026-12-09 — Song rejection diagnostics PR #312 squash-merged

- **Branch / base / head:** Read `CENTER/CURRENT.md` before starting. Created new branch `feat/song-why` from the exact `rubika-agent/main` SHA `8c652345281fc7dfcc795e3b2c421f6edee34a43`. Final PR head: `bb5981a555dd9f2a49c2e110f9baf0b3019745ac`.
- **Exact requested edits:** Applied all five requested edits only. Added `_strip_brackets` and `_why` before `_search_source`; changed bracket stripping in `_rank` and `_simple_query`; added rejection-reason diagnostics for up to five entries when ranking is empty and diagnostics are enabled; inserted `test_why_codes` and `test_strip_brackets` immediately before the untouched `test_youtube_uses_node_runtime`. Every OLD anchor occurred exactly once before replacement.
- **Scope / source verification:** Compared branch against main: exactly two paths changed — `agent/source/song_finder.py` (+35, -2) and `tests/test_song_finder.py` (+9, -0). Branch was two commits ahead, zero behind. Re-read both files from `feat/song-why`; all requested additions/replacements were present once, and the original `test_youtube_uses_node_runtime` and `test_preview_fallback` remained present. Character scan found no code point below U+0020 except LF and no U+2028/U+2029.
- **PR / merge:** [PR #312 — feat(song): explain rejected search candidates](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/312) was squash-merged after all seven core checks on exact head `bb5981a555dd9f2a49c2e110f9baf0b3019745ac` completed **success**. PR is closed/merged. Merge commit: `77119d22c267390c06baaf625dc1a97ab87cec80`; `rubika-agent/main` was re-read at the same SHA.
- **Seven core checks on exact PR head — all success:**
  - `checks` — **success**, [run #48270149422](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48270149422). Log confirms `test_why_codes ... ok` and `test_strip_brackets ... ok`; main unit-test batch: `Ran 1024 tests in 16.574s`. The workflow completed successfully.
  - `brain-tests` — **success**, [run #48270149242](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48270149242).
  - `console-browser-smoke` — **success**, [run #48270149294](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48270149294).
  - CodeQL — initially **neutral** (`2 configurations not found`, later `1 configuration not found`); after waiting and re-reading, final status was **success**, title `No new alerts in code changed by this pull request`, 0 annotations; [check #148185952427](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148185952427).
  - `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` — all **success** in [workflow run #48270142348](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48270142348). Job IDs: `148185612391`, `148185611884`, and `148185612483`, respectively.
- **External check suites:** DeepSource — **queued**, 0 check runs, no alert and no PR comment/finding in the available data. Cloudflare Workers and Pages — **queued**, 0 check runs. Neither is counted as a passed core check.
- **Deploy Worker:** **Not needed and not run.** The merged commit changes only `agent/source/song_finder.py` and `tests/test_song_finder.py`. Re-read `.github/workflows/deploy-worker.yml`: its push path filter covers only `src/**`, `wrangler.jsonc`, and the deploy workflow itself. No Deploy Worker run appeared on merge SHA `77119d22c267390c06baaf625dc1a97ab87cec80`.
- **Settings / workflow boundary:** No workflow was manually dispatched or rerun; no secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-09 — Song YouTube Node runtime PR #311 squash-merged

- **Branch / base / head:** Created new branch `feat/song-yt-node` from current `rubika-agent/main` SHA `81c0d4d4b2ad38484b04d090a030b466c3c84bf3`. Final PR head: `2b229bbc36d19607dc3a31477aec779f18cdc0b9`.
- **Exact requested edits:** Applied only the four requested edits: updated the song-download pip install to `"yt-dlp[default]"` and added the Node version step; added `--js-runtimes node` to the YouTube search call in `_pipeline` and the one in `_yt_search`; inserted `test_youtube_uses_node_runtime` immediately before the untouched `test_preview_fallback`.
- **Scope / source verification:** Compared branch with the exact base: only `.github/workflows/song-download.yml` (+3, -1), `agent/source/song_finder.py` (+2, -2), and `tests/test_song_finder.py` (+9, -0) changed. Re-read all three files from `feat/song-yt-node`; each passed the control-character scan (no code point below U+0020 except LF; no U+2028/U+2029). Existing `test_preview_fallback` remains present and unchanged.
- **PR / merge:** [PR #311 — fix(song): configure yt-dlp Node runtime](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/311) was squash-merged after all seven core checks on exact head `2b229bbc36d19607dc3a31477aec779f18cdc0b9` completed **success**. PR is closed/merged. Merge commit: `8c652345281fc7dfcc795e3b2c421f6edee34a43`; `rubika-agent/main` was re-read at the same SHA.
- **Seven core checks on exact PR head — all success:**
  - `checks` — **success**, [run #48268222737](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48268222737). Unit tests reported `Ran 1022 tests` and `OK (skipped=1)`. The explicit dependency-pin tests both passed: `test_every_workflow_pip_install_is_pinned` and `test_lock_file_has_only_exact_pins`. No test traceback or dependency-pin failure occurred.
  - `brain-tests` — **success**, [run #48268222724](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48268222724).
  - `console-browser-smoke` — **success**, [run #48268222780](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48268222780).
  - CodeQL — **success**, title `No new alerts in code changed by this pull request`, 0 annotations; [check #148179358885](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148179358885).
  - `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` — all **success** in [workflow run #48268216789](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48268216789).
- **External check suites:** DeepSource — **queued**, 0 check runs, no alert reported in the available data. Cloudflare Workers and Pages — **queued**, 0 check runs. Neither is counted as a passed core check.
- **Deploy Worker:** **Not needed and not run.** The squash-merge changes only `.github/workflows/song-download.yml`, `agent/source/song_finder.py`, and `tests/test_song_finder.py`. Re-read `.github/workflows/deploy-worker.yml`: its push path filter covers only `src/**`, `wrangler.jsonc`, and the deploy workflow itself. The push-triggered runs observed on merge SHA `8c652345281fc7dfcc795e3b2c421f6edee34a43` did not include Deploy Worker.
- **Settings / workflow boundary:** No source code was changed after the PR edits. No workflow was manually dispatched or rerun; no secret, variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-09 — Song simple-query fallback PR #310 squash-merged

- **Branch / base / head:** Created new branch `feat/song-simple-query` from current `rubika-agent/main` SHA `bfb326334e8aa60b800118a53c3482436402c199`. Final PR head: `5b71c2e878b8920c11389ae4cdcf231e825fa7c3`.
- **Exact requested edits:** Applied the three requested exact-text edits only: added `_simple_query` and cookie-safe `_yt_search` immediately before `_preview`; added the simplified SoundCloud/YouTube retry before preview fallback in `_pipeline`; inserted `test_dirty_title_retries_with_simple_query` immediately before the untouched `test_song_not_found`. No backslash escape sequences were introduced in the supplied additions.
- **Scope / source verification:** Compared branch with the exact base: only `agent/source/song_finder.py` (+25, -0) and `tests/test_song_finder.py` (+7, -0) changed. Re-read both files from `feat/song-simple-query`; both passed the control-character scan (no code point below U+0020 except LF; no U+2028/U+2029). Existing `test_song_not_found` remains present and unchanged.
- **PR / merge:** [PR #310 — feat(song): retry dirty titles with simplified search](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/310) was squash-merged after all seven core checks on exact head `5b71c2e878b8920c11389ae4cdcf231e825fa7c3` completed **success**. PR is closed/merged. Merge commit: `1ecc735cf76e399f0e341eb836139a24f881adea`; `rubika-agent/main` was re-read at the same SHA.
- **Seven core checks on exact PR head — all success:**
  - `checks` — **success**, [run #48266226411](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48266226411). The new test `test_dirty_title_retries_with_simple_query` explicitly reported `ok`; unit tests reported `Ran 1021 tests` and `OK (skipped=1)`. Remaining CI suite batches completed without failure.
  - `brain-tests` — **success**, [run #48266226173](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48266226173).
  - `console-browser-smoke` — **success**, [run #48266226227](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48266226227).
  - CodeQL — initially **neutral** because two default configurations were not found; after waiting and re-reading, final status was **success**, title `No new alerts in code changed by this pull request`, 0 annotations; [check #148172647199](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148172647199).
  - `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` — all **success** in [workflow run #48266218833](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48266218833).
- **External check suites:** DeepSource — **queued**, 0 check runs, no alert reported in the available data. Cloudflare Workers and Pages — **queued**, 0 check runs. Neither is counted as a passed core check.
- **Deploy Worker:** **Not needed and not run.** The squash-merge changes only `agent/source/song_finder.py` and `tests/test_song_finder.py`. Re-read `.github/workflows/deploy-worker.yml`: its push path filter covers only `src/**`, `wrangler.jsonc`, and the deploy workflow itself. The push-triggered runs observed on merge SHA `1ecc735cf76e399f0e341eb836139a24f881adea` did not include Deploy Worker.
- **Settings / workflow boundary:** No source code was changed after the PR edits. No workflow was manually dispatched or rerun; no secret, variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-09 — Song tools PR #309 squash-merged; Deploy Worker succeeded

- **PR / merge:** [PR #309 — feat(song): add owner tools and configurable daily cap](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/309) was squash-merged after the six owner-approved core checks on exact head `e18591519c706b012531b650637eeb497638f9d8` were re-read as **success**. PR is closed/merged. Merge commit: `bfb326334e8aa60b800118a53c3482436402c199`; `rubika-agent/main` was re-read at the same SHA.
- **Core checks on exact PR head — six success:**
  - `checks` — **success**, [run #48263702599](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263702599).
  - `console-browser-smoke` — **success**, [run #48263702474](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263702474).
  - CodeQL — **success**, no new alerts and 0 annotations; [check #148163925893](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148163925893).
  - `Analyze (actions)` — **success**, check #148163651840.
  - `Analyze (python)` — **success**, check #148163651992.
  - `Analyze (javascript-typescript)` — **success**, check #148163651536.
  - The three Analyze jobs above belong to [workflow run #48263697884](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263697884).
  - `brain-tests` — **not run (path filter, accepted)**. This was an src-only PR changing only `src/song_intake.js`; the owner explicitly accepted the path-filter omission for src-only PRs.
- **Deploy Worker:** Automatically triggered by the merge push and completed **success** on merge commit `bfb326334e8aa60b800118a53c3482436402c199`: [Deploy Cloudflare Worker run #48264880934](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48264880934). Both `Validate Cloudflare API token` and `Deploy Worker` steps succeeded. Wrangler reported `Uploaded rubika-agent`, `Deployed rubika-agent triggers`, and Worker Version ID `4719aedd-347d-43d8-b2f6-0348bcc45540`. Worker URL: https://rubika-agent.h98609294.workers.dev
- **Scope / settings:** PR changed only `src/song_intake.js` (27 additions, 3 deletions). No source code was changed during this verification. No workflow was manually dispatched or rerun; no secret, variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated. This entry is the verification record for the previously documented open PR #309; the earlier pending-merge note below is superseded by this result.

---

## 2026-12-09 — Song tools PR #309 opened; merge held for untriggered brain-tests

- **Branch / base / commit:** Read this file first. Created new branch `feat/song-tools` from the exact `rubika-agent/main` SHA `e2cb4ddcf24f53d18fc2c7802a32c1c898339547`. Commit: `e18591519c706b012531b650637eeb497638f9d8`, message `feat(song): add owner tools and configurable daily cap`.
- **Exact requested changes:** All seven provided OLD anchors were verified to occur exactly once before replacement: the six numbered edits plus the additional command-help line replacement. Only `src/song_intake.js` changed. The new `effectiveCap`, owner `/ابزارها` and `/tools` commands, owner `/آهنگ سقف N` and `/song cap N` parsing (Persian and Latin digits), cap persistence, tools summary, effective-cap status, effective-cap intake enforcement, and updated help string were re-read from the branch.
- **Tests:** `tests/song_intake_check.mjs` and `tests/test_song_intake.py` were inspected. No existing test asserts the exact old help line; the test file blob remained unchanged, so no test was edited. In the automatic `checks` run, `tests/test_song_intake.py::SongIntakeTest::test_node_checks` passed. The main unit-test batch reported `Ran 1020 tests` and `OK (skipped=1)`; subsequent suite batches also passed.
- **Scope / control-character verification:** Branch comparison against main showed exactly one changed path, `src/song_intake.js`; one commit ahead and zero behind. The file was re-read from `feat/song-tools`: no code point below U+0020 except LF, and no U+2028/U+2029.
- **PR:** [#309 — feat(song): add owner tools and configurable daily cap](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/309), base `main`, head `e18591519c706b012531b650637eeb497638f9d8`; state **open, not merged**.
- **Seven core checks on exact PR head — six success, one pending/not triggered:**
  - `checks` — **success**, [run #48263702599](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263702599). Its 23 steps completed successfully; main unit tests included 1,020 passing tests with one skip; the song-intake Node check passed. Subtitle, Mob X, audio decode, speech gate, Worker unit tests, and self-test also passed. Live Worker smoke and credential verification were skipped by the workflow.
  - `console-browser-smoke` — **success**, [run #48263702474](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263702474).
  - CodeQL — initially **neutral** because two default configurations were not found; after re-reading, final status was **success**, title `No new alerts in code changed by this pull request`, zero annotations; [check #148163925893](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148163925893).
  - `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` — all **success** in [run #48263697884](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48263697884).
  - `brain-tests` — **pending / not triggered**. Re-read `.github/workflows/brain-ci.yml`: its PR path filter includes `src/index.js`, `agent/brain/**`, `migrations/**`, `tests/**`, and `.github/workflows/**`, but not `src/song_intake.js`. This PR changes only `src/song_intake.js`, so the workflow did not run. No manual workflow dispatch was performed. Because the owner's merge gate requires all seven core checks to be success, this missing check blocks merge.
- **External checks:** DeepSource — **queued**; Cloudflare Workers and Pages — **queued**. Neither reported an alert/finding in the available check-suite data. They are not represented as passed.
- **Deploy Worker:** **Not yet run; no merge occurred.** The PR changes `src/song_intake.js`, so after a future merge the path-filtered Deploy Worker workflow is expected to run automatically. This task did not dispatch any workflow manually.
- **Merge decision:** **Not squash-merged.** PR #309 remains open because `brain-tests` did not trigger under its current path filter and therefore the seven-success condition is not met. No extra path/test file was added merely to force that workflow.
- **Settings boundary:** No secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated. No workflow was manually dispatched or rerun.

---

## 2026-12-09 — Song rank fix PR #308 squash-merged

- **Branch / base:** Created new branch `feat/song-rank-fix` from then-current `rubika-agent/main` SHA `b5c28815d2054eeb9543aaaaa203541727953e75`. While CI was running, main advanced by two commits that changed only `artifacts/termux_collection_state.json` and `artifacts/termux_discovery.json`; both requested target files were unchanged. Rebased the feature branch onto the updated main `6b837873bfe0f7cb7787e05417cf645c69100b80`, preserving the same two target-file blob contents. Final PR head: `17ffa88f99b15a812ee68d333e2db9565a11d5d4`.
- **Exact requested edits:** Applied the five exact-text edits to only `agent/source/song_finder.py` and `tests/test_song_finder.py`. All five OLD anchors matched exactly once before replacement. The new ranking regression test was inserted immediately before the existing `test_listing_with_nonzero_exit_is_still_used`; that existing test and all other tests remain present and were not weakened.
- **Scope / character verification:** Final compare against main showed exactly two changed paths: `agent/source/song_finder.py` and `tests/test_song_finder.py`; one commit ahead and zero behind. Re-read both files from the final branch and scanned every code point: no character below U+0020 except LF, and no U+2028/U+2029.
- **PR / merge:** [PR #308 — fix(song): improve ranking for bracketed titles and artist lists](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/308) was squash-merged. Merge commit: `e2cb4ddcf24f53d18fc2c7802a32c1c898339547`. PR was re-read as closed/merged and `rubika-agent/main` was re-read at that exact SHA. The merge diff contains only the two expected paths.
- **Seven core checks on exact final head `17ffa88f99b15a812ee68d333e2db9565a11d5d4` — all success:**
  - `checks` — **success**, [run #48261686431](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48261686431). Unit tests, subtitle tools, libass matrix upload, Mob X subtitle pipeline, audio decode, speech gate, Worker unit tests, and self-test all succeeded. Live Worker smoke and credential verification were skipped by the workflow.
  - `brain-tests` — **success**, [run #48261686135](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48261686135).
  - `console-browser-smoke` — **success**, [run #48261686104](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48261686104).
  - CodeQL — initially **neutral** because two default configurations were not found; after re-reading, final status was **success**, title `No new alerts in code changed by this pull request`, zero annotations; [check #148157184607](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148157184607).
  - `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` — all **success** in [run #48261678363](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48261678363).
- **DeepSource / Cloudflare external checks:** Both remained **queued**, with no alert or finding reported in the available check data at the final pre-merge read. They are not represented as passed.
- **Deploy Worker:** **Not needed and not run.** The PR changes only Python files; no `src/**`, `wrangler.jsonc`, or deploy-workflow path changed. Re-read `.github/workflows/deploy-worker.yml`: its push path filter covers only `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`. No Deploy Worker run appeared on the merge SHA.
- **Workflow / settings boundary:** No workflow was manually dispatched or rerun. No secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-09 — Song name-only fallback PR #307 squash-merged

- **Base / branch / commit:** Read this file first. Created feat/song-name-only from the exact rubika-agent/main SHA 6ca28503e4b5e07389ecf6592540fc3dab56fa30. Created one commit 61db80051a195d44bd3ee2d25c8352a48affbca5, message: feat(song): send identified name when audio is unavailable.
- **Exact requested edit scope:** Applied the five provided exact-text edits across exactly two files: agent/source/song_download.py and tests/test_song_download.py. EDIT 6 was reserved and made no change. OLD anchors for edits 1–5 each matched exactly once. The two requested new tests were inserted before the existing test_no_secrets_printed; existing tests/assertions were not removed or weakened.
- **Pre-merge verification:** Compared the branch against main: exactly two changed paths, one commit ahead, zero commits behind. Re-read both files from feat/song-name-only; scanned every code point and found no control character below U+0020 except LF, and no U+2028/U+2029. The original test_no_secrets_printed remained present.
- **PR / merge:** PR #307 — feat(song): send identified name when audio is unavailable (https://github.com/hosseinasgari898989-dev/rubika-agent/pull/307) was opened against main, then squash-merged only after all seven core checks on exact head 61db80051a195d44bd3ee2d25c8352a48affbca5 reported success. Merge commit: b5c28815d2054eeb9543aaaaa203541727953e75. PR was re-read as closed/merged and rubika-agent/main was re-read at the exact same SHA. The merge diff contains only the two paths listed above.
- **Seven core checks on exact PR head — all success:**
  - brain-tests — success, run #48258630727 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48258630727).
  - checks — success, run #48258630465 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48258630465). The Run unit tests step completed successfully; no test traceback/failure was reported.
  - console-browser-smoke — success, run #48258630544 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48258630544).
  - CodeQL — initially neutral because one default configuration (javascript-typescript) was not found; after re-reading, final status was success, zero annotations; check #148146835941 (https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148146835941).
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in run #48258628562 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48258628562).
- **DeepSource / external checks:** DeepSource remained queued, with no check-run result or alert reported at the final read; it is not counted as passed. Cloudflare Workers and Pages also remained queued.
- **Deploy Worker:** Not needed and not run. The merged commit changes only Python files and contains no src/** path. Re-read .github/workflows/deploy-worker.yml: its push path filter is limited to src/**, wrangler.jsonc, and .github/workflows/deploy-worker.yml. The push-triggered runs observed on merge SHA b5c28815d2054eeb9543aaaaa203541727953e75 were Cloud bootstrap checks and Console Playwright smoke only; no Deploy Worker run appeared.
- **PR #306:** Confirmed PR #306 (https://github.com/hosseinasgari898989-dev/rubika-agent/pull/306) is closed/merged; merge commit and then-current main SHA: 6ca28503e4b5e07389ecf6592540fc3dab56fa30.
- **Song download diagnostic log lines:** No cookie value is included below.
  - Run #48256432187 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48256432187):
        2026-12-09T07:58:50.7382243Z song_diag soundcloud results_10
        2026-12-09T07:58:58.8966735Z song_diag youtube results_5
        2026-12-09T07:59:10.6718947Z song_diag soundcloud results_3
        2026-12-09T07:59:19.3650972Z song_diag youtube results_5
  - Latest observed Song download run #48257916406, run number 31 (https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48257916406):
        2026-12-09T08:08:20.8532395Z song_diag soundcloud results_10
- **Workflow / settings boundary:** This task did not manually dispatch or rerun any workflow. No secret, repository variable, gate, Worker setting, Rubika message, or publishing action was changed or initiated. Cookie values were not printed.

---

## 2026-12-08 — Song Runner PR #305 squash-merged

- **Pre-merge gate re-read:** Immediately before merge, PR #305 was open, not draft, mergeable, and its head was exactly `b70c88a054b4d879c5310d5d3d0bd9c19a0d9194`. All seven requested checks on that exact head were completed with **success**: `brain-tests`, `checks`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)`.
- **Branch / history:** Existing branch `feat/song-runner`; no new branch or PR. The three commits on the PR branch were:
  - `c64bcdfdebb16c6094dab95254ef14b8fe947d48` — `feat(song): song runner (Python job + workflow)`.
  - `faffce4b5e83a8f2c66202ff21e6dd976b589010` — `test(song): build the NUL test input with chr(0) instead of a raw byte`.
  - `b70c88a054b4d879c5310d5d3d0bd9c19a0d9194` — `test(song): build special characters with chr() instead of text escapes`.
- **Root cause:** When the test file was written, textual escapes such as backslash-n and backslash-u2028 were converted into real characters. This left actual newlines inside quoted Python strings and initially a raw NUL byte, causing the test module import/compile failures. The tests were corrected by constructing special characters with `chr()` (including `chr(0)`, `chr(10)`, and `chr(0x2028)`). The existing assertions and test intent were preserved; no assertion was deleted or weakened.
- **Merge:** PR [#305 — feat(song): song runner (Python job + workflow)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/305) was squash-merged with title `feat(song): song runner (Python job + workflow)`. Merge commit: `b39840bd4974f64b4eb7e42a4ed0cd937fb17768`. PR was re-read as closed/merged, and `rubika-agent/main` was re-read at the same SHA.
- **Changed paths:** Exactly `agent/source/song_download.py`, `.github/workflows/song-download.yml`, and `tests/test_song_download.py`; no `src/**` path changed.
- **Post-merge automation:** No Deploy Worker run appeared in the push-triggered workflow runs observed on merge SHA `b39840bd4974f64b4eb7e42a4ed0cd937fb17768`; the observed runs were Cloud bootstrap checks and Console Playwright smoke only. No Deploy Worker run is expected because the PR changed no `src/**` path.
- **Run status update (2026-12-09):** `.github/workflows/song-download.yml` is a manual `workflow_dispatch` workflow and has since been run by the owner on `main` SHA `6ca28503e4b5e07389ecf6592540fc3dab56fa30`. Runs #27–#31 (`48256432187`, `48256552513`, `48256906001`, `48257251321`, `48257916406`) all completed **success**. The old note saying the workflow had not been run is stale. This report did not dispatch or rerun the workflow.
- **Settings boundary:** No secret, variable, gate, Worker configuration, or publishing setting was changed. No workflow was manually dispatched or rerun.

---

## 2026-12-08 — Song Runner PR #305 opened; stopped on test import error

- **Base / precondition:** Read `CENTER/CURRENT.md` first. Verified latest `rubika-agent/main` is exactly `46b6f70ff4a28c800b86eafd4b62f687a00e98f3` (the successful PR #304 merge). Confirmed `src/song_api.js` exists on main (blob `13a5706fd4ff373895af299f595be72888bac99d`) and `src/song_intake.js` exists on main (blob `2c5dd2e6b2fa7401b16d689b29fe8a9585fee853`).
- **Branch / commit:** Created `feat/song-runner` from that exact main SHA. Commit `c64bcdfdebb16c6094dab95254ef14b8fe947d48`, message `feat(song): song runner (Python job + workflow)`.
- **Exact file scope:** Added exactly three NEW files, and GitHub's commit diff reports exactly these three paths:
  - `agent/source/song_download.py`
  - `.github/workflows/song-download.yml`
  - `tests/test_song_download.py`
  All three files were re-read from GitHub and have exactly one trailing newline. The YAML was re-read after push: it contains **zero backslash characters**, all three exact expressions `${{ secrets.AGENT_API_TOKEN }}`, `${{ secrets.RUBIKA_TOKEN }}`, `${{ secrets.YT_COOKIES }}`, and no placeholder text.
- **PR:** [#305 — feat(song): song runner (Python job + workflow)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/305), base `main`, exact head `c64bcdfdebb16c6094dab95254ef14b8fe947d48`; **open, not merged**.
- **Seven core checks on exact head `c64bcdfdebb16c6094dab95254ef14b8fe947d48`:**
  - `brain-tests` — **success**, [run #48063246910](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063246910).
  - `checks` — **failure**, [run #48063246765](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063246765).
  - `console-browser-smoke` — **success**, [run #48063246883](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063246883).
  - CodeQL — initially **neutral** while default configurations were missing; after the required re-read, **success** with zero annotations, [check #147466860259](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/147466860259).
  - `Analyze (actions)` — **success**, job [#147466479256](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063240899/job/147466479256).
  - `Analyze (javascript-typescript)` — **success**, job [#147466479305](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063240899/job/147466479305).
  - `Analyze (python)` — **success**, job [#147466478575](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48063240899/job/147466478575).
- **Exact test failure:** In `checks` run #48063246765, Python unittest reported:
  ```
  ERROR: test_song_download (unittest.loader._FailedTest.test_song_download)
  ImportError: Failed to import test module: test_song_download
  Traceback (most recent call last):
    File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/unittest/loader.py", line 396, in _find_test_path
      module = self._get_module_from_name(name)
    File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/unittest/loader.py", line 339, in _get_module_from_name
      __import__(name)
  SyntaxError: source code string cannot contain null bytes

  Ran 992 tests in 19.207s
  FAILED (errors=1, skipped=1)
  ```
  Re-reading `tests/test_song_download.py` from the exact head confirmed it contains an actual NUL byte. The failing area is the last line inside `CaptionTests.test_limits_and_cleanup`: the intended escaped test string for `Line1\nLine2\x00 \u2028x` became literal control characters in the committed source. This import error is the direct cause. Per instruction, **no code was changed after the failure**.
- **Additional CI artifact error:** The same `checks` job then failed `Upload real libass subtitle layout matrix PNGs`: `No files were found with the provided path: /home/runner/work/_temp/subtitle-layout-matrix/*.png. No artifacts will be uploaded.` The earlier `subtitle-bidi/*.png` upload also warned that no files were found, but used `if-no-files-found: warn`.
- **CodeQL / DeepSource:** CodeQL completed **success** with zero annotations. At the final inspection, the DeepSource check suite was still `queued` with zero check runs; no DeepSource alert was observed. It is not counted as passed.
- **Decision / deployment:** Stopped on the `checks` test failure as instructed; PR #305 was **not** squash-merged. No Deploy Worker run is expected or required for these changes because the PR contains only Python, test, and workflow files and no `src/**` path. No merge occurred, so no deployment was triggered.
- **Workflow / settings boundary:** No workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-08 — Song Worker PR #304 CodeQL fix, squash-merged and deployed

- **CodeQL exact edit:** On the existing `feat/song-worker` / PR #304 branch, OLD text `    if (String(url).includes("api.github.com")) {` was verified to occur exactly once in `tests/song_intake_check.mjs`. Replaced only that line with `    if (new URL(String(url)).hostname === "api.github.com") {`. The file was re-read from commit `c6618e3adf1c8e4ef811cd508f405dafedf2dcc5`: new text occurs exactly once and OLD text zero times.
- **Commit:** `c6618e3adf1c8e4ef811cd508f405dafedf2dcc5`, message `test(song): compare the GitHub host exactly (CodeQL incomplete URL substring sanitization)`. GitHub reports exactly one changed path: `tests/song_intake_check.mjs`.
- **Seven core checks on exact head `c6618e3adf1c8e4ef811cd508f405dafedf2dcc5`: all success.**
  - `brain-tests` — **success**, [run #48061998862](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061998862).
  - `checks` — **success**, [run #48061998777](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061998777).
  - `console-browser-smoke` — **success**, [run #48061998726](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061998726).
  - CodeQL — initially **neutral** while the default JavaScript/TypeScript and Python configurations were missing; after the required re-read, **success** with zero annotations, [check #147462439596](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/147462439596).
  - `Analyze (actions)` — **success**, job [#147462165486](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061986418/job/147462165486).
  - `Analyze (javascript-typescript)` — **success**, job [#147462165928](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061986418/job/147462165928).
  - `Analyze (python)` — **success**, job [#147462165915](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48061986418/job/147462165915).
- **DeepSource:** its check suite was still queued and had zero check runs at final pre-merge inspection; no DeepSource alert or PR discussion finding was reported. It is not counted as a pass.
- **Merge:** PR [#304](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/304) was squash-merged. Merge commit: `46b6f70ff4a28c800b86eafd4b62f687a00e98f3`. PR state re-read as closed/merged. Commit diff contains the expected 13 PR paths, including `src/**`.
- **Main verification:** `rubika-agent/main` was re-read and matched the merge commit exactly: `46b6f70ff4a28c800b86eafd4b62f687a00e98f3`.
- **Automatic Deploy Worker:** expected because the PR changed `src/**`; push-triggered run [#48062400127](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48062400127) completed **success** on merge SHA `46b6f70`. All deployment steps completed successfully, including `Deploy Worker`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-08 — Song Worker PR #304 targeted fixes; stopped on CodeQL alert

- **Branch / commit:** Existing branch `feat/song-worker`; parent `19a2ed754fd90e9e4e71e1ad6a3af884b933e9bf`. Created commit `b46ad22fa694c42527a0d56dbfc0eea1e8ec4843` with the exact requested message: `fix(song): close the array bracket in the API test; text without a link gets an invalid_link reply`.
- **Exact edits:** Both OLD anchors were verified to occur exactly once before editing. Replaced only:
  - `tests/song_api_check.mjs`: `["non-string file_id", { file_id: 5 }]) {` → `["non-string file_id", { file_id: 5 }]]) {`.
  - `src/song_links.js`: `if (!r || !r.request) return null;` → the requested object return with `reason: "invalid_link"`.
  Both files were re-read from the new commit: each new text is present and each OLD text is absent.
- **Commit scope:** GitHub reports exactly two changed paths: `src/song_links.js` and `tests/song_api_check.mjs`. No other code path was changed.
- **PR:** [#304](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/304) remains **open, not merged**; head is exactly `b46ad22fa694c42527a0d56dbfc0eea1e8ec4843`.
- **Seven core checks observed on that exact head:**
  - `brain-tests` — **success**, [run #48003420004](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48003420004).
  - `checks` — **success**, [run #48003419905](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48003419905). No test failure or traceback was reported.
  - `console-browser-smoke` — **pending** (still in progress at the stop snapshot), [run #48003419996](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48003419996).
  - `CodeQL` — **failure**, one annotation, check [#147264051720](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/147264051720).
  - `Analyze (actions)` — **success**.
  - `Analyze (javascript-typescript)` — **success**.
  - `Analyze (python)` — **success**.
- **Exact CodeQL blocker:** Rule/title `Incomplete URL substring sanitization`; path `tests/song_intake_check.mjs`, line 36; code: `if (String(url).includes("api.github.com")) {`. GitHub Advanced Security's PR annotation says: `'api.github.com' can be anywhere in the URL, and arbitrary hosts may come before or after it.` [Code-scanning alert #20](https://github.com/hosseinasgari898989-dev/rubika-agent/security/code-scanning/20). This is outside the two authorized edits and was not changed.
- **DeepSource:** No separate DeepSource check or alert was present in the inspected check-run / PR discussion data; it is not counted as passed.
- **Decision / deployment:** Stopped on the CodeQL failure as instructed; PR was **not** squash-merged. Because there was no merge, the automatic Deploy Worker run has not been triggered or checked. The PR changes `src/**`, so the deploy workflow remains expected only after a future merge.
- **Workflow / settings boundary:** No workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-07 — Song Worker PR #304 opened; stopped on failing unit tests

- **Branch / base / commit:** `feat/song-worker` was created from `rubika-agent/main` SHA `8b9b944804d3303691b6d0b8e352685decbc30de`. Commit: `19a2ed754fd90e9e4e71e1ad6a3af884b933e9bf`, message `feat(song): // song finder Worker side (intake, API, limits, real progress)`.
- **Exact requested scope:** exactly 9 new files and 4 modified files (13 paths total). All 8 OLD edit anchors occurred exactly once before replacement; each replacement occurred exactly once. The 9 new files were re-read from the branch: all Git blob SHAs matched the created blobs and each file had exactly one trailing newline.
- **PR:** [#304 — feat(song): // song finder Worker side (intake, API, limits, real progress)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/304), base `main`, exact head `19a2ed754fd90e9e4e71e1ad6a3af884b933e9bf`; **open, not merged**.
- **Seven core checks observed on that exact head before stopping:**
  - `brain-tests` — **success**.
  - `checks` — **failure**; Actions run [#47809830243](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47809830243).
  - `console-browser-smoke` — **pending** at the stopping snapshot.
  - CodeQL — **neutral** on both reads; summary says two default configurations were not found (`/language:javascript-typescript` and `/language:python`), with zero annotations. This is not a reported alert finding.
  - `Analyze (actions)` — **success**.
  - `Analyze (javascript-typescript)` — **pending** at the stopping snapshot.
  - `Analyze (python)` — **pending** at the stopping snapshot.
- **Exact test failures from the `checks` run:** the Python suite ran 991 tests and ended `FAILED (failures=2, skipped=1)`.
  1. `tests/test_song_api.py::SongApiTest.test_node_checks`: `tests/song_api_check.mjs:148` produced `SyntaxError: Unexpected token ')'` while parsing the `for (const [label, body] of ...` validation loop. Python traceback location: `tests/test_song_api.py:20`, `self.assertEqual(res.returncode, 0, res.stdout + res.stderr)`.
  2. `tests/test_song_links.py::SongLinksTest.test_node_checks`: assertion output `FAIL: text without link refused with a reason`; `1 of 44 checks failed`. Python traceback location: `tests/test_song_links.py:20`, same `assertEqual`.
  - A subsequent artifact step also reported no files for `/home/runner/work/_temp/subtitle-layout-matrix/*.png`; this is an additional job error, not another Python test.
- **Action taken:** stopped immediately after observing the test failure; no code was changed after the failure and PR #304 was not merged. Because it was not merged, the automatic Deploy Worker run has not been triggered/checked yet.
- **Settings/workflow boundary:** no workflow was manually dispatched or rerun; no secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated. DeepSource did not appear as a separate check in the inspected check-run list and is not reported as passed.

---

## 2026-12-06 — Song finder CodeQL fix PR #303 squash-merged

- **Requested exact edits:** On the existing branch `feat/song-finder-module` / [PR #303](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/303), both OLD texts in `tests/test_song_finder.py` were verified to occur exactly once before editing. Only these two replacements were made:
  - Added `from urllib.parse import urlparse` immediately after `from unittest import mock`.
  - Replaced `if "api.deezer.com" in url:` with `if urlparse(url).hostname == "api.deezer.com":`.
  No other code edits were made. The resulting file was re-read from GitHub; the new import and exact hostname condition each occur once, the old condition occurs zero times, and the file retains its trailing newline.
- **Commit / branch:** commit `d2913a816f3f1741ee02e47ced485fabc0ff8318` on the same branch, message `test(song): compare the Deezer host exactly (CodeQL py/incomplete-url-sanitization)`. The commit diff contains exactly one file, `tests/test_song_finder.py`, with exactly one import addition and one condition replacement.
- **PR / merge:** [PR #303 — feat(song): song_finder module (identify and fetch the real audio file)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/303) was **squash-merged** after all seven core checks succeeded on exact head `d2913a816f3f1741ee02e47ced485fabc0ff8318`. Squash merge commit and resulting `rubika-agent/main` SHA: `f2899c5a61cbb2c46f690300398827cb7fcc8a2d`; main was re-read and matched the merge SHA. PR changed exactly two paths: `agent/source/song_finder.py` and `tests/test_song_finder.py`; 834 additions / 0 deletions.
- **All seven core checks on exact head `d2913a816f3f1741ee02e47ced485fabc0ff8318` completed with success:**
  - `brain-tests` — **success**, [run #47680180172](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47680180172).
  - `checks` — **success**, [run #47680179962](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47680179962). Main Python suite ran 988 tests in 14.517s (`OK (skipped=1)`); all 33 `test_song_finder` test cases reported `ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47680180050](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47680180050).
  - CodeQL — initially **neutral** because two default configurations were not found; a subsequent re-read returned **success**, [check #146179318408](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/146179318408), output: `No new alerts in code changed by this pull request`, zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47680172765](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47680172765).
- **DeepSource:** no separate DeepSource check/status context or alert was present in the inspected check-run and commit-status lists; it is not counted as a pass.
- **Deploy Worker:** **not required and not triggered**. The Deploy Worker workflow push filter includes only `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; neither changed path matches. The post-merge push-run list for merge SHA `f2899c5a61cbb2c46f690300398827cb7fcc8a2d` contained Cloud bootstrap checks and Console Playwright only, with no Deploy Worker run.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-06 — Song finder module PR #303 opened; stopped on CodeQL alert

- **Branch baseline / PR:** `feat/song-finder-module` was created from latest `rubika-agent/main` SHA `c5e53d223b7ab78fae2a1d98bb6d0edff0e082d9`. [PR #303 — feat(song): song_finder module (identify and fetch the real audio file)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/303) is **open and not merged**.
- **Commit / head:** one commit `d707d6ae4e6b2cd4e8da0796427aa94197b553ee`, message `feat(song): song_finder module (identify and fetch the real audio file)`.
- **Exact scope:** compare against main shows exactly two new files, **833 additions / 0 deletions**, no existing app files changed:
  - `agent/source/song_finder.py` — blob `cc5a33827fb234b175e6cf06cccb5be45ddb7e47`, 433 lines.
  - `tests/test_song_finder.py` — blob `220ba11c7d7acd49941247c7a2271dae986ff493`, 400 lines.
  Both files were re-read from the branch; their Git blob SHAs matched the created blobs and each ends with exactly one newline.
- **Seven core checks on exact head `d707d6ae4e6b2cd4e8da0796427aa94197b553ee`:**
  - `brain-tests` — **success**, [run #47679443661](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47679443661).
  - `checks` — **success**, [run #47679443595](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47679443595). Main Python suite ran 988 tests in 18.261s (`OK (skipped=1)`); all 33 `test_song_finder` tests reported `ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47679443734](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47679443734).
  - CodeQL — initially **neutral** while default configurations were missing; subsequent re-read reported **failure** due to one new **High** severity alert, [check #146177031166](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/146177031166). Rule: `py/incomplete-url-sanitization`; title: `Incomplete URL substring sanitization`; annotation: `tests/test_song_finder.py:103`; message: `The string api.deezer.com may be at an arbitrary position in the sanitized URL.` The highlighted test-double condition is `if "api.deezer.com" in url:`. No code was changed after this alert. PR merge was stopped as requested.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47679440064](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47679440064).
- **DeepSource:** no separate DeepSource alert/check was present in the inspected check-run/status list before stopping; not counted as a pass.
- **Deploy Worker:** **not required and not triggered**; the PR is Python-only and changes no Worker source/configuration.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-06 — Song probe V2 PR #302 squash-merged

- **Branch baseline / PR:** `feat/song-probe-v2` was created from latest `rubika-agent/main` SHA `993216e40aa7f01df14c5d1c26b79872ff40096f`. [PR #302 — feat(song): probe v2 with ffmpeg and non-YouTube sources](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/302) was squash-merged after all seven required core checks succeeded.
- **PR head / merge:** feature commit and final PR head `af53d44bb1b6e0b7d8cb792a4ff903ebafa78220`; squash merge commit and resulting `rubika-agent/main` SHA `f2f2f0a56cd7d798bd167a08948d86430ed5320a`. PR #302 is merged; main was re-read and matched the merge SHA.
- **Exact scope:** exactly three existing files changed, **174 additions / 2 deletions**:
  - `.github/workflows/song-probe.yml` — added the ffmpeg installation step before tool-version output; blob `74b4d2704c9ff280ac62bc9281a4cba57f9ab858`.
  - `agent/source/song_probe.py` — added read-only byte-count probes for Deezer preview, Saavn, Piped, and Invidious; streamed chunks are counted and not saved; blob `1dfa969f252245c2bea64728c6945f1c91f4d3fa`.
  - `tests/test_song_probe.py` — added routed HTTP fake-session coverage and expanded run-output assertions; blob `6229bba33b076ee1ae433833ac045a9fbe15cd24`.
  All requested OLD anchors were verified to occur exactly once before editing. The pre-merge and post-merge compares show only these three paths. All three files were re-read from GitHub and end with exactly one newline. The YAML was re-read after editing and after merge: **zero backslashes**, one ffmpeg step, and all eight `${{` expressions preserved.
- **All seven core PR checks on exact head `af53d44bb1b6e0b7d8cb792a4ff903ebafa78220` completed with success:**
  - `brain-tests` — **success**, [run #47646765640](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47646765640).
  - `checks` — **success**, [run #47646765751](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47646765751). Main Python suite ran 958 tests; all 18 `test_song_probe` cases reported `ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47646765528](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47646765528).
  - CodeQL — initially **neutral**; a later re-read on the same head returned **success**, [check #146073597128](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/146073597128), output: `No new alerts in code changed by this pull request`, zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47646762669](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47646762669).
- **DeepSource:** no separate DeepSource check or status context was present in the final PR check/status lists; it is not counted as a pass and no alert was reported.
- **Deploy Worker:** **not required and not triggered**. The Deploy Worker push filter covers only `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; none changed. The post-merge push-run list contained Cloud bootstrap checks and Console Playwright only, with no Deploy Worker run.
- **Workflow / settings boundary:** `song-probe.yml` remains manual-only (`workflow_dispatch`) and was not manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-06 — Song source manual evidence probe PR #301 squash-merged

- **Branch baseline / PR:** `feat/song-probe` was created from latest `rubika-agent/main` SHA `aaf936eb0aed34ffaecddbf3f79d660ad7002a38`. [PR #301 — feat(song): manual evidence probe for song sources](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/301) was squash-merged after all seven required core checks succeeded.
- **PR head / merge:** final PR head `6f75c14ae08e0d25e8f0556dd984aeb577256789`; squash merge commit and resulting `rubika-agent/main` SHA: `332b0acb978a038e647c6ca80c60e01a168441c5`. PR is closed/merged; main was re-read and matched the merge SHA.
- **Exact scope:** exactly three new files, **433 additions / 0 deletions**, with no existing files changed:
  - `agent/source/song_probe.py` — manual yt-dlp source delivery probe, optional temporary Cobalt attempt, sample metadata and optional Shazam recognition; blob `a9f3db0826ed8375cdee2dc33ca212de77b34177`, 191 lines.
  - `.github/workflows/song-probe.yml` — manual-only `workflow_dispatch` workflow; blob `76c4ea52c27e4860738850aa66589c397e8d132b`, 110 lines.
  - `tests/test_song_probe.py` — focused probe/source/Cobalt/sample tests; blob `9c84f652c90c96ac99b63aeefc524d74e41c9400`, 132 lines.
  All three files were re-read from the feature branch and again from main. Each ends with exactly one newline and the blob SHAs match. The YAML was independently re-read from GitHub after push and after merge; it contains **zero backslash characters**. The pre-merge and post-merge compares showed only these three paths.
- **All seven core PR checks on exact head `6f75c14ae08e0d25e8f0556dd984aeb577256789` completed with success:**
  - `brain-tests` — **success**, [run #47622187276](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47622187276).
  - `checks` — **success**, [run #47622187332](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47622187332). Main Python suite ran 951 tests in 23.143s; all 11 `test_song_probe` tests reported `ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47622187331](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47622187331).
  - CodeQL — initially **neutral**; a later re-read on the same head returned **success**, [check #145995666594](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145995666594), output: `No new alerts in code changed by this pull request`, zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47622184986](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47622184986).
- **External check suites:** Cloudflare Workers and Pages and DeepSource remained **queued**, with no check runs or alert details available at the final pre-merge read; they are not counted as passes.
- **Deploy Worker:** **not required and not triggered**. The PR changed only Python source/tests and the manual song-probe workflow. The Deploy Worker push filter covers only `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; none changed. The Actions run list for merge SHA `332b0acb978a038e647c6ca80c60e01a168441c5` contained no Deploy Worker run.
- **Workflow / settings boundary:** the song-probe workflow was not manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — D1 vault-backup Actions expression fix PR #300 squash-merged

- **Branch baseline / PR:** `fix/d1-backup-env-expressions` was created from `rubika-agent/main` SHA `e45309668c1482fe35d4852bbf9201472c253458`. [PR #300 — fix(d1-backup): remove escaping from Actions expressions](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/300) was squash-merged after all seven required checks succeeded.
- **PR head / merge:** final PR head `06bb7d285f0e73867545ef8196db336d23c68462`; squash merge commit and resulting `rubika-agent/main` SHA: `2dce2329a1c2d04063addd9a447398d5910d20b4`. PR is closed/merged; main was re-read and matched the merge SHA.
- **Exact scope:** exactly one existing file changed, **3 additions / 3 deletions**: `.github/workflows/d1-backup.yml`. Only the unintended leading backslash was removed from these three GitHub Actions expressions:
  - `AGENT_API_TOKEN: ${{ secrets.AGENT_API_TOKEN }}`
  - `RUBIKA_TOKEN: ${{ secrets.RUBIKA_TOKEN }}`
  - `STORAGE_PROVIDERS_JSON: ${{ vars.STORAGE_PROVIDERS_JSON || '' }}`
  All three old lines matched exactly once before editing; all three corrected lines appear exactly once after editing. Post-merge compare showed only this one path.
- **All seven required PR checks on exact head `06bb7d285f0e73867545ef8196db336d23c68462` completed with success:**
  - `brain-tests` — **success**, [run #47565637387](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47565637387).
  - `checks` — **success**, [run #47565637408](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47565637408).
  - `console-browser-smoke` — **success**, [run #47565637419](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47565637419).
  - CodeQL — **success**, [check #145816851090](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145816851090); output: `No new alerts in code changed by this pull request`.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47565634844](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47565634844).
- **External check suites:** Cloudflare Workers and Pages and DeepSource were still **queued** with zero check runs at the final pre-merge review; they are not counted as passes.
- **Deploy Worker:** **not required and not triggered**. The Deploy Worker push filter includes only `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; this PR changed none of those paths. The post-merge Actions run list contained no Deploy Worker run.
- **D1 backup execution:** the workflow was **not manually dispatched or rerun**. Its triggers are the daily schedule and `workflow_dispatch`; merging the workflow-file fix did not run the D1 backup. No backup upload or Rubika vault message was initiated.
- **Settings boundary:** no GitHub Secret, Variable, D1 data, Rubika destination, Worker configuration, gate, or publishing state was changed.
- **Rollback:** this squash merge can be reversed safely with a separate Git revert commit; no history rewrite or force-push is needed.

---

## 2026-12-05 — Daily D1 vault backup and restore SQL generator PR #299 squash-merged

- **Branch baseline / PR:** `feat/d1-backup-job` was created from latest `rubika-agent/main` SHA `407381c2883424e164c5ffe02383122a79b7e9bf`. [PR #299 — feat(d1): daily D1 backup to the vault channel and restore SQL generator](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/299) was squash-merged.
- **PR head / merge:** final PR head `d92606180cb1e3d2daede95188591ba496d4caad`; squash merge commit and resulting `rubika-agent/main` SHA: `e45309668c1482fe35d4852bbf9201472c253458`. PR state is closed/merged; main was re-read and matched the merge SHA.
- **Exact scope:** exactly five new files, **780 additions / 0 deletions**, with no existing files changed:
  - `agent/storage/d1_backup.py` — daily 19-table D1 export using the authenticated backup paging/state API, gzip compression, Rubika vault upload, and a seven-entry retention index; blob `33dcfab00859677da08eda782aeef94bdd6ee3c7`, 236 lines.
  - `agent/storage/d1_restore.py` — validates a backup document and generates reviewable SQL to stdout; never connects to or executes against a database; blob `25b36deb05ff0257c7296b7b2fd060bf1a759030`, 134 lines.
  - `tests/test_d1_backup.py` — backup paging, upload, retention, failure, size-limit and safe-output tests; blob `3e4df4b816c2892789e796e1fa76a4a8010cc1b7`, 250 lines.
  - `tests/test_d1_restore.py` — SQL quoting, allowlist/name validation, table filter, SQLite round-trip and CLI tests; blob `4c6068cd0f38a140d2add3dccb86c29ac7a7226a`, 125 lines.
  - `.github/workflows/d1-backup.yml` — daily schedule at 03:17 UTC; blob `a909c571c145ee6b4d129ced54a5d813b288b7ef`, 35 lines.
  All five files were re-read from the feature branch; every blob SHA matched and every file ended with exactly one newline. The final compare contained only those five paths.
- **All seven core PR checks on exact head `d92606180cb1e3d2daede95188591ba496d4caad` completed with success:**
  - `brain-tests` — **success**, [run #47564367114](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47564367114).
  - `checks` — **success**, [run #47564367061](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47564367061). Main Python suite ran 940 tests in 18.337s; result `OK (skipped=1)`. All 15 `test_d1_backup` cases and all 7 `test_d1_restore` cases reported `ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47564367064](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47564367064).
  - CodeQL — initially returned neutral while default configurations were settling; a later re-read on the same head returned **success**, [check #145812817908](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145812817908), with output `No new alerts in code changed by this pull request`.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47564365197](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47564365197).
- **DeepSource:** no DeepSource check or alert was present in the PR check list or commit status; it is not counted as a pass.
- **Deploy Worker:** **not required and not triggered**. The PR changed only Python source/tests and `.github/workflows/d1-backup.yml`; no `src/**`, `wrangler.jsonc`, or `.github/workflows/deploy-worker.yml` path changed. The Deploy Worker push filter was verified to include only those three path groups, and no Deploy Worker run appeared for merge SHA `e45309668c1482fe35d4852bbf9201472c253458`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun; the new daily backup workflow itself was not manually triggered. No secret, variable, gate, destination, Worker setting, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — Daily vault backup API PR #298 squash-merged; Worker deployed successfully

- **Branch baseline / PR:** `feat/d1-backup-worker` was created from latest `rubika-agent/main` SHA `134e9bc89696a49bd13b5dc1176082a59d879742`. [PR #298 — feat(d1): backup API for the daily vault backup](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/298) was squash-merged.
- **PR head / merge:** final PR head `3155a3cec25222e0eacce559c5a4cb3d6eccdbbb`; squash merge commit and resulting `rubika-agent/main` SHA: `407381c2883424e164c5ffe02383122a79b7e9bf`.
- **Exact scope:** exactly three new files plus the two requested edits in `src/worker_entry.js`; GitHub compare reported **4 changed paths, 371 additions / 0 deletions**:
  - `src/backup_api.js` — new authenticated backup paging API for the 19-table allowlist; excludes secret-like panel_state keys and the backup index from paged exports; the only supported state write is key `d1_backup_index`; blob `22971e1436610e4e57ccb483f5c489a24b4c0e0b`, 151 lines.
  - `tests/backup_api_check.mjs` — in-memory SQLite/D1-shim checks for auth, routing, invalid JSON/tables/cursors/limits, 1,200-row paging, missing tables, secret filtering, index state round-trip and size limit, DB failures, and allowlist exclusions; blob `7ffce7b57ad8da5439497146a55bf09e30eb2597`, 176 lines.
  - `tests/test_backup_api.py` — Python unittest wrapper for the Node check; blob `d9295fbf45324534e63917215a6d53639701af90`, 39 lines.
  - `src/worker_entry.js` — imports `handleBackupApi` and routes `/api/backup/*` to it; blob `5a65e47d739c46c2a303d0ae5ae00fba95e613cc`.
  All four files were re-read from the branch and verified with exactly one trailing newline. The final compare contained only those four paths.
- **All seven core PR checks on exact head `3155a3cec25222e0eacce559c5a4cb3d6eccdbbb` completed with success:**
  - `brain-tests` — **success**, [run #47563561171](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47563561171).
  - `checks` — **success**, [run #47563561085](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47563561085). Main Python suite ran 918 tests in 15.194s; `test_backup_api_checks (test_backup_api.BackupApiTest.test_backup_api_checks) ... ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47563561097](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47563561097).
  - CodeQL — initially returned neutral because two default configurations were not found; a later re-read on the same head returned **success**, [check #145810267028](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145810267028), with output `No new alerts in code changed by this pull request` and zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47563559278](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47563559278).
- **DeepSource:** no DeepSource check or alert was present in the PR check list; it is not counted as a pass.
- **Automatic Deploy Worker:** [run #47563738078](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47563738078) completed with **success** on merge SHA `407381c2883424e164c5ffe02383122a79b7e9bf`. Cloudflare token validation and deployment both succeeded. Wrangler reported Worker `rubika-agent` deployed to `https://rubika-agent.h98609294.workers.dev`, schedule `*/30 * * * *`, and Version ID `73a0da1f-88da-4d63-97de-8dfc41be1271`. The deployment log showed `env.DB` bound to `rubika-agent-db` and `env.AI`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, or Rubika publishing setting was changed. The Worker deployment was triggered automatically by the merge push.

---

## 2026-12-05 — D1 daily capacity guard PR #297 squash-merged; Worker deployed successfully

- **Branch baseline / PR:** `feat/d1-guard` was opened against `main` SHA `2d96b52f6e057c3e945eda96e9016b45233efe9b`. [PR #297 — feat(d1): daily capacity guard, purge old log rows, owner warning at 70%](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/297) was squash-merged.
- **PR head / merge:** final PR head `232335d984ea481b751aeef972fffda81a7d1d96`; squash merge commit and resulting `rubika-agent/main` SHA: `9c8365c3ed7825e467bb01a2fd417c63cbfe71ce`.
- **Exact scope:** exactly three new files plus the two requested edits in `src/worker_entry.js`; GitHub compare reported **4 changed paths, 225 additions / 1 deletion**:
  - `src/d1_guard.js` — new daily D1 guard, retention windows for six LOG tables, bounded purge batches, size/usage calculation, once-daily 70% owner PV warning, and `RUBIKA_D1_GUARD=off` kill switch; blob `be9082e777545d53eb3b69b51e334c00afaac5e2`, 90 lines.
  - `tests/d1_guard_check.mjs` — new in-memory SQLite D1 shim coverage for retention, missing tables, batching, size percentage, once-daily execution, owner warning, kill switch, and protected history tables; blob `bcb84010f252218e6c58c7bf2e28b7fdbc177f53`, 99 lines.
  - `tests/test_d1_guard.py` — new Python wrapper for the Node check; blob `372922588753698f5f13c026aa1a7c49b9f532ee`, 27 lines.
  - `src/worker_entry.js` — imports `runD1Guard` and awaits/defer-runs it after the base scheduled handler; blob `906b4cd08230fde57d3bc3c7347e70cc251f12b0`.
  All three new files and the edited Worker entry were verified with exactly one trailing newline. No other path was changed.
- **All seven core PR checks on exact head `232335d984ea481b751aeef972fffda81a7d1d96` completed with success:**
  - `brain-tests` — **success**, [run #47560577175](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47560577175).
  - `checks` — **success**, [run #47560577254](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47560577254). Main unit suite ran 917 tests in 18.388s; `test_d1_guard.D1GuardTest.test_node_checks ... ok`; no traceback or failed test.
  - `console-browser-smoke` — **success**, [run #47560577176](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47560577176).
  - CodeQL — initially returned neutral, then a later re-read on the same head returned **success**, [check #145800830994](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145800830994); output: `No new alerts in code changed by this pull request`, zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47560575324](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47560575324).
- **DeepSource:** no DeepSource check or alert was present in the PR check list; it is not counted as a pass.
- **Automatic Deploy Worker:** [run #47560745066](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47560745066) completed with **success** on merge SHA `9c8365c3ed7825e467bb01a2fd417c63cbfe71ce`. Token validation and the deploy step succeeded. Wrangler reported Worker `rubika-agent` deployed to `https://rubika-agent.h98609294.workers.dev`, schedule `*/30 * * * *`, and Version ID `c3a46e68-8a4d-4259-85d4-dd261e885b1c`. The deployment log showed `env.DB` bound to `rubika-agent-db` and `env.AI`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, or Rubika publishing setting was changed. The Worker deployment was triggered automatically by the merge push.

---

## 2026-12-05 — Cobalt photo-post downloader PR #296 squash-merged; all seven core checks green; Worker deploy not required

- **Branch baseline:** `feat/dl-photo-python` was created from the latest `rubika-agent/main` SHA `af1a9dc555a201a12d35c662adabdf51874a7836`.
- **PR / merge:** [PR #296 — feat(dl): photo posts (Instagram carousels, TikTok slideshows) through Cobalt](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/296) was squash-merged. Final PR head: `bbdfb34c0ea688f85e56d874c7c9b386422bbcfb`; squash merge commit and resulting `rubika-agent/main` SHA: `8b573aa48cf709e7212808891cde13f3e669e72a`.
- **Exact scope:** exactly two new files and three existing files changed, **418 additions / 3 deletions**:
  - `agent/source/media_photos.py` — new Cobalt-backed photo-post fetcher; blob `a36cc7d360c04429626b05e7495836aa3911f9dc`, 146 lines.
  - `tests/test_media_photos.py` — new helper/start/fetch tests; blob `dae1a39b834400a115ce5ed028379a4bafccd483`, 152 lines.
  - `agent/source/media_download.py` — photo-post classification and separate multi-image upload flow; blob `bc7005998a544f00e90a1cbb076d674f532dee77`.
  - `tests/test_media_download.py` — classification and photo-process regression coverage; blob `bb97c69a59863f2114c60071ffc50ac3765712f4`.
  - `.github/workflows/media-download.yml` — Node.js 22, pnpm 9.6.0, pinned Cobalt checkout, requests install, workflow name and timeout updates; blob `375c86c74626a9adda987265e0124dac4465f6c0`.
  Both new files were verified to end with exactly one newline. All ten OLD-text edit anchors were checked to occur exactly once before changes. The final compare contained only these five paths.
- **All seven core PR checks on exact head `bbdfb34c0ea688f85e56d874c7c9b386422bbcfb` completed with success:**
  - `brain-tests` — **success**, [run #47532511227](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47532511227).
  - `checks` — **success**, [run #47532511266](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47532511266). Main Python suite ran 916 tests successfully; the log explicitly shows all 14 `test_media_photos` tests passed. Additional subtitle/audio/Worker checks and self-test also completed successfully; live Worker smoke and Rubika credential verification were skipped by workflow conditions.
  - `console-browser-smoke` — **success**, [run #47532511222](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47532511222).
  - CodeQL — initially **neutral** while the two default language configurations were unavailable; a later re-read on the same head returned **success**, [check #145712757705](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145712757705), with zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in [run #47532508948](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47532508948).
- **DeepSource:** no DeepSource check run or alert was present in the PR check list; it is not counted as a pass. No real CodeQL alert was reported in the final CodeQL check.
- **Non-failing test warnings:** the log includes Python `ResourceWarning` messages for unclosed temporary image-file writers in the supplied test helpers; the unit suite still completed successfully. No test traceback or failed test was reported.
- **Deploy Worker:** **not required and not triggered**. The PR changed only Python source/tests and `.github/workflows/media-download.yml`; it changed no `src/**`, `wrangler.jsonc`, or `.github/workflows/deploy-worker.yml`. The current Deploy Worker workflow's push path filter is limited to those three paths, and no Deploy Worker run appeared for merge SHA `8b573aa48cf709e7212808891cde13f3e669e72a`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — TikTok photo-post intake and no-cache handling PR #295 squash-merged; all seven core checks green; Worker deployed

- **Branch baseline:** `feat/dl-photo-worker` was created from the latest `rubika-agent/main` SHA `b6cef0526b9a11472f88efc7ca5eca2ec0bf04be` at branch creation.
- **PR / merge:** [PR #295 — feat(dl): accept TikTok photo posts, no_cache mark for photo sets](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/295) was squash-merged. Final PR head: `e229832424d6a6f5ecc0caf66b3d35d227026070`; squash merge commit and `rubika-agent/main` SHA at merge: `af1a9dc555a201a12d35c662adabdf51874a7836`.
- **Exact scope:** exactly six existing files changed, **12 additions / 5 deletions**:
  - `src/dl_links.js` — TikTok `/@user/photo/{id}` URLs now parse as `tt:{id}` photo-post requests.
  - `tests/test_dl_links.py` — expected TikTok photo key updated to `tt:7301234567890123456`.
  - `src/dl_api.js` — `/api/dl/mark` skips inserting cache rows when `no_cache: true`.
  - `tests/dl_api_check.mjs` — regression test verifies a completed multi-photo result does not populate `dl_cache`.
  - `tests/dl_intake_check.mjs` — removed the obsolete rejection expectation for TikTok photo posts.
  - `src/dl_intake.js` — status message no longer says the download is preparing a video.
  The PR diff was verified to contain only those six paths.
- **All seven core PR checks on exact head `e229832424d6a6f5ecc0caf66b3d35d227026070` completed with success:**
  - `brain-tests` — **success**, [run #47531396014](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47531396014).
  - `checks` — **success**, [run #47531396088](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47531396088). Unit tests, subtitle tools, Mob X subtitle pipeline, audio decode, speech gate, Cloudflare Worker unit tests, and self-test succeeded. Live Worker smoke and Rubika credential verification were skipped by workflow conditions.
  - `console-browser-smoke` — **success**, [run #47531395991](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47531395991).
  - CodeQL — initially returned neutral while default language configurations were settling; a later re-read on the same head returned **success**, check [#145709320600](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145709320600), with zero annotations.
  - `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — all **success** in workflow run [#47531393203](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47531393203).
- **DeepSource:** no DeepSource check run or alert was present in the PR's returned check list; it is not counted as a pass.
- **Deploy Worker:** the automatic push-triggered [Deploy Cloudflare Worker run #47531587530](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47531587530) completed with **success** on merge SHA `af1a9dc555a201a12d35c662adabdf51874a7836`.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker configuration, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — Media probe whitespace parsing and Cobalt HTTP 400 error details PR #294 squash-merged; all seven core checks green

- **Branch baseline:** `fix/media-probe-split-cobalt-error` was created from the latest `rubika-agent/main` SHA `b64731ef4ffa3f9c46d18e238db2c6649b0278d6`.
- **PR / merge:** [PR #294 — Fix media probe URL splitting and Cobalt error reporting](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/294) was squash-merged. Commit message: `fix(media-probe): split links on whitespace and keep Cobalt error codes`. Final PR head: `d534410339ff2ce6a8bb0b9264a45425cf34c48c`; squash merge commit and resulting `rubika-agent/main` SHA: `27c39a46139c1a0baea6882010df73f7339a3aa1`.
- **Exact scope:** exactly three existing files changed, **18 additions / 9 deletions**:
  - `.github/workflows/media-probe.yml` — blob `d3e96383326850dc1ba3381dfb67ec5b05b99da5`
  - `agent/source/media_probe.py` — blob `30a6ffbcd1939426d206f29bdbe6a6883d450eeb`
  - `tests/test_media_probe.py` — blob `0e5e2f5c71bb013d58fcd1af828c57f212f313d7`
  The requested parsing change now splits on whitespace and commas; the Cobalt probe preserves structured JSON error details even when the response is HTTP 400; tests cover both cases; the workflow input description now says links may be separated by spaces. The diff was re-read, and all three main-branch blob SHAs match the final PR head. No other path changed.
- **All seven core checks on exact PR head `d534410339ff2ce6a8bb0b9264a45425cf34c48c` completed with success:**
  - `brain-tests` — **success**, [run #47510415209](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47510415209), check #145644144766.
  - `checks` — **success**, [run #47510415218](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47510415218), check #145644144968. Unit tests, subtitle tools tests, Mob X subtitle pipeline tests, audio decode tests, speech gate tests, Cloudflare Worker unit tests, and self-test completed successfully; live Worker smoke and bot/channel credential verification were skipped by workflow conditions.
  - `console-browser-smoke` — **success**, [run #47510415206](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47510415206), check #145644144977.
  - CodeQL — initially **neutral** because two language configurations were reported missing; a later re-read on the same head showed **success**, check #145644267376, with zero annotations and no alert.
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all **success** in workflow run [#47510414305](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47510414305); checks #145644144881, #145644144696, and #145644144909 respectively.
- **DeepSource / external checks:** DeepSource remained **queued**, with no check-run conclusion or alert returned; it is not counted as a pass. Cloudflare Workers and Pages also remained queued and are not among the seven core checks.
- **Deploy Worker:** not needed. Its push path filter is limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; none of the three changed paths match.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun; only the normal automatic PR checks ran. No secret, variable, gate, destination, Worker source, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — Media probe manual evidence PR #293 squash-merged; all seven core checks green

- **Branch baseline:** feat/media-probe was created from the latest rubika-agent/main SHA a0e2f744964a1ee4260abb56e51d86e3783b1d3d.
- **PR / merge:** [PR #293 — Media probe: manual evidence for Instagram/TikTok links](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/293) was squash-merged. Requested commit message: feat(media): manual evidence probe for Instagram/TikTok links. Final PR head: 496ca7a74d511809eaace9e276da05f85b6240ec; squash merge commit: df2e55662d03e3235683f18e897cfa3685ad055b.
- **Exact scope:** exactly three new files, **301 additions / 0 deletions**, with no other paths changed:
  - .github/workflows/media-probe.yml — blob a0aada945db880ea86d54ca1ba462349661f88b8
  - agent/source/media_probe.py — blob 102d4ace6a1f2c244ca43a7f3807e55abb227769
  - tests/test_media_probe.py — blob f61c9b41a3bc208e6ef9e0e049b5717a7082e07
  All three merged blob SHAs were re-read from main and matched the feature commit; every file ends with exactly one newline.
- **All seven core checks on exact PR head 496ca7a74d511809eaace9e276da05f85b6240ec completed with success:**
  - brain-tests — **success**, [run #47508004872](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47508004872), check #145636595403.
  - checks — **success**, [run #47508004864](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47508004864), check #145636595557.
  - console-browser-smoke — **success**, [run #47508004856](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47508004856), check #145636595278.
  - CodeQL — **success**, check #145636736604; zero annotations and output "No new alerts in code changed by this pull request".
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all **success** in workflow run [#47508003468](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47508003468); checks #145636594929, #145636594926, and #145636594643 respectively.
- **DeepSource:** no DeepSource check or alert was returned for this PR; it is not counted as a pass.
- **Deploy Worker:** not needed. The deploy workflow push path filter is limited to src/**, wrangler.jsonc, and .github/workflows/deploy-worker.yml; none of the three changed paths match.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker source, Rubika message, or publishing action was changed or initiated.

---

## 2026-12-05 — Media-download yt-dlp error-tail logging PR #292 squash-merged; all seven core checks green

- **PR / branch:** [PR #292 — Log a short yt-dlp failure tail in media-download Actions runs](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/292) was squash-merged from `fix/dl-log-yt-dlp-error`. The branch started from `rubika-agent/main` SHA `59a5201032acdde6f053e10b8f8c1239e482fdbf`; final PR head: `a749acdd62236ac43f7efab9d4a6ee00e97b987b`; squash merge commit and resulting `rubika-agent/main` SHA: `678a974a79fb98d655ef0aecca885a669ab12fef`. PR #292 is closed/merged.
- **Exact scope:** exactly two files changed, 12 additions and zero deletions: `agent/source/media_download.py` and `tests/test_media_download.py`. When yt-dlp produces no video file, the downloader now prints its return code and final 400 stderr characters, replacing newlines with ` | `, before returning the existing classification. The requested regression test captures stdout and checks this message. The PR diff was re-read; no other path changed.
- **Targeted test evidence:** the Cloud bootstrap job log explicitly shows `test_failure_prints_a_short_stderr_tail_for_the_actions_log ... ok`. The unit suite reported `Ran 887 tests` and `OK (skipped=1)`.
- **All seven core checks on exact head `a749acdd62236ac43f7efab9d4a6ee00e97b987b` completed with success:**
  - `brain-tests` — success, [run #47504303145](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47504303145), check #145625018071.
  - `checks` — success, [run #47504303036](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47504303036), check #145625017628.
  - `console-browser-smoke` — success, [run #47504303035](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47504303035), check #145625017618.
  - CodeQL — initially reported neutral because two language configurations were not found; re-read on the same head later showed **success**, check #145625141282, with zero annotations and no alert in the final check result.
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47504301054](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47504301054); checks #145625015004, #145625014869, and #145625015046 respectively.
- **DeepSource:** no DeepSource check appeared in the PR check list; it is not counted as passed. No DeepSource alert was returned.
- **Deploy Worker:** not needed. Its `push` path filter is limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; neither of the two changed paths matches. The post-merge push run list contained Cloud bootstrap checks and Console Playwright smoke, but no Deploy Worker run.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. No secret, variable, gate, destination, Worker source, or Rubika publishing/message action was changed or initiated.

---

## 2026-12-05 — yt-dlp float and Termux official mirror fallback PR #290 squash-merged; all seven core checks green

- **PR / branch:** [PR #290 — Fix yt-dlp floating version and Termux mirror fallback](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/290) was squash-merged from `fix/ytdlp-float-termux-mirror`. The branch started from `rubika-agent/main` SHA `cb45fb5547c2ff84241890359aa9fe42a0935458`; final PR head was `735fb8cf921a63bf1c34a8f6b128aaaf9c1ff3a2`; squash merge commit and resulting `rubika-agent/main` SHA: `59a5201032acdde6f053e10b8f8c1239e482fdbf`. PR #290 is closed/merged.
- **Exact scope:** exactly these seven files changed, with 43 additions and 8 deletions: `requirements-lock.txt`, `requirements.txt`, `.github/workflows/mob-x-free-live-check.yml`, `.github/workflows/termux-docker-discovery.yml`, `.github/workflows/termux-docker-smoke.yml`, `termux/pkg_index_retry.sh`, and `tests/test_termux_pkg_index_retry.py`. The lock no longer pins yt-dlp; `requirements.txt` now requires `yt-dlp>=2026.8.19`; the three requested workflow installs use unpinned `yt-dlp`. The Termux retry script falls back to the two requested official mirrors on retry attempts one and two. The test helper accepts an optional `PREFIX`, and the two requested mirror fallback/preservation tests were added. The PR diff was re-read and matched the requested edits; no other path changed.
- **All seven core checks on exact head `735fb8cf921a63bf1c34a8f6b128aaaf9c1ff3a2` completed with success:**
  - `brain-tests` — success, [run #47503902992](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47503902992), check #145623772637.
  - `checks` — success, [run #47503902973](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47503902973), check #145623772531. Unit tests, subtitle tools, Mob X subtitle pipeline, audio decode, speech gate, Cloudflare Worker unit tests, and self-test all succeeded. The live Worker smoke and Rubika credential verification steps were skipped.
  - `console-browser-smoke` — success, [run #47503902975](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47503902975), check #145623774113.
  - CodeQL — initially reported neutral while two language configurations were not found; a later re-read on the same head showed **success**, check #145623930495, with zero annotations. No CodeQL alert was reported in the final check result.
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47503901114](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47503901114); checks #145623769955, #145623770105, and #145623770118 respectively.
- **DeepSource:** no DeepSource check appeared in the PR check list; it is not counted as passed. No DeepSource alert was returned.
- **Deploy Worker:** not needed. The deploy workflow's `push` path filter is limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; none of the seven changed files match.
- **Post-merge automatic health smoke:** [run #47504027517](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47504027517) completed with success. Its only operational step was the read-only `Verify deployed Worker health and D1 connection`; this is not a Worker deployment. No `Deploy Worker` run was triggered.
- **Workflow / settings boundary:** no workflow was manually dispatched or rerun. The PR triggered the normal automatic PR checks only. No secret, variable, gate, destination, Worker source, or Rubika publishing/message action was changed or initiated.

---

## 2026-12-05 — Downloader random-cleanup flaky test PR #285 squash-merged; all seven core checks green

- **PR / branch:** [PR #285 — test: prevent dl intake random cleanup flake](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/285) was squash-merged from `fix/dl-intake-flaky-random-cleanup-2026-12-05`. The branch head was `90f8fc92f45d0d8eecd8fda23c60518fda0017ea`; squash merge commit: `6499dfd49abf4f7581dacc878028d6f3b445ac1d`. PR #285 is closed/merged.
- **Exact scope:** exactly one file changed, `tests/dl_intake_check.mjs`, with one added line and zero deletions. The test now sets `Math.random = () => 0.99` immediately before the existing `GROUP` constant so the 2% random cleanup cannot remove its fake rows. Production `src/dl_intake.js` was not changed.
- **All seven core checks on exact final head `90f8fc92f45d0d8eecd8fda23c60518fda0017ea` completed successfully:**
  - Cloud bootstrap checks [run #47429976067](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47429976067) — **success**.
  - Console Playwright smoke [run #47429976289](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47429976289) — **success**.
  - Agent brain checks [run #47429976125](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47429976125) — **success**.
  - Analyze (actions) [check #145380377970](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145380377970), Analyze (javascript-typescript) [check #145380378518](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145380378518), and Analyze (python) [check #145380378855](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145380378855) — all **success**.
  - CodeQL [check #145380690950](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145380690950) — **success**, output: `No new alerts in code changed by this pull request`. The earlier `2 configurations not found` message was no longer present.
- **Diagnosis recorded:** the prior post-merge failure `tests/test_dl_intake.py` line 193 (`1 !== 4`) was a flaky test caused by the 2% random cleanup in `src/dl_intake.js` occasionally deleting test-created fake rows with `done_at=1`. It was **not caused by Node.js 24 and not caused by the dependency lock**.
- **Workflow / settings boundary:** all checks ran automatically from the PR. No workflow was manually dispatched or rerun; no other workflow was run. No secrets, variables, gates, destinations, or Rubika messages/publishing actions changed.

---

## 2026-12-05 — Python dependency lock PR #279 squash-merged; seven core PR checks green

- **PR / branch:** [PR #279 — Lock Python dependencies across CI and scheduled workflows](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/279) was squash-merged from `feat/dependency-lock-guard-2026-12-05`. The branch started from `rubika-agent/main` SHA `e8dfb9a78190e27483947d10cb812f5605a273fd`. Final PR head: `d33234ec70a830e48a8aaf93d2e6ec2063416c6c`; squash merge commit and resulting `rubika-agent/main` SHA: `dcc422d852c0096aa5acd4bb212896ebcf0d64f5`. PR #279 is closed/merged; read-only comparison confirmed `main` is identical to the merge SHA.
- **Owner-uploaded guard:** `tests/test_dependency_pins.py` was added unchanged. Its Git blob SHA `2341b04d3d665327fef182b92be65d630dd0d67f` exactly matches the uploaded source.
- **Dependency lock source:** `requirements-lock.txt` contains 47 exact package pins taken from the successful `Cloud bootstrap checks` installation output of PR #278 run [#47330443835](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330443835). It includes `fastapi==0.165.1`, `opentelemetry-api==1.45.3`, `starlette==1.10.0`, and `yt-dlp==2026.08.19`. No versions were inferred from the failing five-hour run.
- **Scope:** added `requirements-lock.txt` and `.github/dependabot.yml`; changed 33 workflow files so requirements-file installs use `-c requirements-lock.txt` and direct non-exact installs are constrained. `.github/workflows/media-download.yml` now installs yt-dlp through the constraints file. `relay/Dockerfile` copies and uses the lock. No additional `termux/` Dockerfile or script using `pip install -r requirements.txt` was found. The only other test edit was one expected command string in `tests/test_main_channel_preflight.py`, updated after its exact-string assertion failed on the new constraint option; no assertion was weakened.
- **PR checks on exact final head `d33234ec70a830e48a8aaf93d2e6ec2063416c6c`: all seven core checks succeeded.** Cloud bootstrap checks [run #47428515900](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428515900), including `Ran 858 tests`, `OK (skipped=1)`; the two tests in `test_dependency_pins.py` and the adjusted preflight expectation all passed. Console Playwright smoke [run #47428515943](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428515943); Agent brain checks [run #47428515927](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428515927); Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47428504765](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428504765); CodeQL [check #145375636628](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145375636628) — **success**, output: `No new alerts in code changed by this pull request`.
- **DeepSource:** no DeepSource check/status or alert was returned for the final PR head. Do not treat this as a DeepSource pass; no DeepSource alert was observed.
- **JavaScript package manager audit:** no root `package.json`, `package-lock.json`, `npm ci`, or `npm install` path exists in `rubika-agent`. The workflow that installs Cobalt checks out `imputnet/cobalt` at fixed commit `a636575b09de1fc55d9b8cd98cac88f5f2f16b42` and runs `pnpm install --frozen-lockfile`; that exact Cobalt revision contains `pnpm-lock.yaml` and declares `pnpm@9.6.0`. No npm files were changed.
- **Post-merge automation:** no Deploy Worker run was required. `.github/workflows/deploy-worker.yml` triggers on `main` only when `src/**`, `wrangler.jsonc`, or the deploy workflow itself changes; none were in this PR. The automatic Deployed Worker health smoke check [run #47428972479](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428972479) succeeded, confirming Worker health and D1 connection. The sanitized full handoff bundle [run #47428972238](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428972238) succeeded; post-merge Rubika main-channel credential preflight [run #47428972502](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428972502) succeeded.
- **Post-merge downloader test failure — root cause confirmed by PR #285:** the automatic Cloud bootstrap run [#47428972337](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428972337) failed in `tests/test_dl_intake.py::DlIntakeTest::test_node_checks`; `tests/dl_intake_check.mjs:193` expected `4` but received `1`. The cause was a flaky test: the 2% random cleanup in production `src/dl_intake.js` could delete the fake test rows whose `done_at=1`. This was **not a Node.js 24 issue and not a dependency-lock issue**. PR #285 makes the test deterministic by setting `Math.random = () => 0.99` in `tests/dl_intake_check.mjs`; production `src/dl_intake.js` remains unchanged.
- **Post-merge Console Playwright smoke:** [run #47428972286](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47428972286) completed with conclusion **success**.
- **Safety boundary:** no secrets, variables, gates, destinations, or Rubika messages/publishing actions changed. No workflow was manually dispatched or rerun; the five-hour downloader workflow was not manually run. The merge push triggered only normal automatic checks.

---

## 2026-12-04 — Downloader owner controls PR #278 squash-merged; all seven core checks and Deploy Worker succeeded

- **PR / branch:** [PR #278 — Add downloader to owner bot power and help](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/278) was squash-merged from `feat/dl-owner-controls-2026-12-04`. The branch was created from `rubika-agent/main` SHA `9594bb3fa0196d09832c53f20dfc41c73d7057e6`; final PR head: `e2512a0a61a24d63eeff34bce48e3cc3dee8f8a2`.
- **Exact source changes:** `src/bot_power.js` adds `"media-download.yml"` to `BOT_POWER_WORKFLOWS`; `src/art_intake.js` adds the downloader control line to `OWNER_HELP`. These are the same two requested one-line insertions from the initial PR commit `27ad2abd7ed2b38fa461f66671d7cad761537d09`.
- **Owner-authorized test correction:** the initial Cloud bootstrap run failed because `tests/worker.test.mjs:6070` expected six workflow results while the list now contains seven. On the same feature branch, commit `e2512a0a61a24d63eeff34bce48e3cc3dee8f8a2` changed exactly three lines within the `Bot power switch` test block: the comment count 6→7, `off.results.length` expectation 6→7, and the ON-case call split `calls.slice(6)`→`calls.slice(7)`. No assertion was removed or weakened; no other test was changed.
- **Scope verification:** branch comparison against the merge base showed exactly three changed paths: `src/art_intake.js` (+1), `src/bot_power.js` (+1), and `tests/worker.test.mjs` (+3/−3). No additional file changed.
- **All seven core checks on final head `e2512a0a61a24d63eeff34bce48e3cc3dee8f8a2` completed successfully:** Cloud bootstrap checks [run #47330443835](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330443835); Console Playwright smoke [run #47330443841](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330443841); Agent brain checks [run #47330443806](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330443806); Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47330435702](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330435702); CodeQL [check #145032677399](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145032677399) — **success**.
- **External suites at pre-merge inspection:** Cloudflare Workers and Pages and DeepSource were still **queued**, with no conclusion; these were not counted among the seven core checks.
- **Squash merge / resulting `rubika-agent/main` SHA:** `089c48ad5d0abc77d22dab964ad37269816a5856`. Post-merge read-only verification confirmed PR #278 is closed/merged and `main` points to this exact SHA.
- **Automatic Deploy Worker:** [run #47330852383](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47330852383), event `push`, exact merge SHA `089c48ad5d0abc77d22dab964ad37269816a5856`, conclusion **success**. The `deploy` job and `Deploy Worker` step succeeded. Wrangler 4.86.0 reported Worker Version ID `5c3ac043-4aa0-4ffe-87a3-6c901401677f`; deployed URL: https://rubika-agent.h98609294.workers.dev.
- **Workflow / secret boundary:** no workflow was manually dispatched or rerun; no secret, variable, or gate was changed. The Deploy Worker run was triggered automatically by the merge push. No media-download workflow execution, actual Instagram/TikTok download, Rubika message, or publishing action was initiated by this task.

---

## 2026-12-04 — Downloader step 3 PR #277 merged; CodeQL clear; Deploy Worker succeeded

- **Branch / baseline:** `feat/dl-api-step3`, created from `rubika-agent/main` SHA `84704120ae45c4a544ea65a95ca448f85f0c676a`.
- **Six uploaded Step 3 files:** all six Git blob SHAs on the feature branch match the uploaded originals byte-for-byte:
  - `src/dl_api.js` — `670a9aa4b804a8c36bfe8dac4343873991ca4a8e`
  - `agent/source/media_download.py` — `d09d33c30ca9f01b0a4f5532eaf0356936279898`
  - `.github/workflows/media-download.yml` — `6883012ad85f31eed82b77579871bda54da0236e`
  - `tests/dl_api_check.mjs` — `793d43c61f7a68a6b6fe6ef391372af02c50e4da`
  - `tests/test_dl_api.py` — `025971788894962fb1666c2f18855973f67cdf94`
  - `tests/test_media_download.py` — `618b3b122ce8470ead06ba2eea28bbfb0fe4f35c`
- **Worker entry integration:** `src/worker_entry.js` blob `86e4b29e20a2da899f9d762c8551d98eec922a87`. Exactly the two requested edits were applied: import `handleDlApi` after `handleArtApi`, and route `/api/dl/` before the existing unchanged `/api/art/` block. The branch diff contains exactly seven paths: six new files and this one modified file; 634 additions / 0 deletions.
- **PR:** [#277 — Downloader step 3: Worker API and manual media workflow](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/277), squash-merged. Final PR head `096b24b0c58741a6cbd2cc57bc908b18838949ad`; merge commit and resulting `rubika-agent/main` SHA: `9594bb3fa0196d09832c53f20dfc41c73d7057e6`.
- **All seven core checks on the final PR head completed successfully:** Cloud bootstrap checks [run #47328576054](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47328576054); Console Playwright smoke [run #47328576126](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47328576126); Agent brain checks [run #47328575978](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47328575978); Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47328571507](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47328571507); CodeQL [check #145026301049](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145026301049) — **success**.
- **External suites at pre-merge inspection:** DeepSource and Cloudflare Workers and Pages were still **queued**, with no conclusion or alert returned. They are recorded as pending, not passed.
- **Automatic Deploy Worker:** [run #47328903369](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47328903369), event `push`, exact merge SHA `9594bb3fa0196d09832c53f20dfc41c73d7057e6`, conclusion **success**. The `deploy` job and `Deploy Worker` step both succeeded. Wrangler 4.86.0 reported Worker Version ID `c51f890d-be52-46f0-a5bb-f6c7ad42e452`; deployed URL: https://rubika-agent.h98609294.workers.dev.
- **Workflow / secret boundary:** `media-download.yml` is manual-only (`workflow_dispatch`) with a 15-minute timeout. It was not dispatched or run. It references the existing `AGENT_API_TOKEN` and `RUBIKA_TOKEN` secrets, the optional `DL_INSTAGRAM_COOKIES` secret, and optional `RUBIKA_DL_MAX_MB` variable; no secret values, variables, gates, or destinations were changed. No real TikTok/Instagram download or Rubika group post was tested.

---

## 2026-12-04 — Downloader step 2 PR #276 merged; CodeQL clear; Deploy Worker succeeded

- **Supersedes the earlier blocked status entry below:** the owner supplied a replacement `dl_intake_check.mjs`; it was whole-file replaced on the same `feat/dl-intake-step2` branch. Exact Git blob SHA `af9fc1dcd006685e441c34f9b32a5d75f3a5e0f9` matches the owner's uploaded file byte-for-byte (**11,932 bytes**, UTF-8, LF, final newline). The replacement uses `new URL(u).hostname === "api.github.com"`; the two old `includes("api.github.com")` checks are absent.
- **Replacement commit / final PR head:** `14dbbcc329e93545211f55d4bef32c27ad4c7c74` on `feat/dl-intake-step2`.
- **Scope verification:** branch still contained exactly four paths versus `main`: `src/art_intake.js`, `src/dl_intake.js`, `tests/dl_intake_check.mjs`, and `tests/test_dl_intake.py`. Post-replacement blob SHAs on the merged `main` confirm the other three files were unchanged: `src/art_intake.js` `7a17533b3cd95e0175167dcc99249dd37fc44a9f`; `src/dl_intake.js` `beea362ad04ee7f94bf7b0a9eab8675de04ddf4c`; `tests/test_dl_intake.py` `8d159d1a2c3c3201d58cb75ae0cce4f3c8bdfaf6`.
- **All seven core checks on final head `14dbbcc329e93545211f55d4bef32c27ad4c7c74` completed successfully:** Cloud bootstrap checks [run #47324540699](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47324540699); Console Playwright smoke [run #47324540663](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47324540663); Agent brain checks [run #47324540766](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47324540766); Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all success in workflow run [#47324534214](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47324534214); CodeQL [check #145012493102](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145012493102) — **success**, output: `No new alerts in code changed by this pull request`.
- **PR:** [#276 — Downloader step 2: connect group intake to Art handler](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/276) was squash-merged. Merge commit / resulting `rubika-agent/main` SHA: `32f49e32d14bab2b5bdcb44c2f2ade09be593edb`.
- **Automatic Deploy Worker:** [run #47324801570](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47324801570), event `push`, exact head SHA `32f49e32d14bab2b5bdcb44c2f2ade09be593edb`, conclusion **success**. `deploy` job and `Deploy Worker` step both succeeded. Wrangler 4.86.0 reported Worker Version ID `25d37120-9416-488c-a284-a07c79395c85`; deployed URL: https://rubika-agent.h98609294.workers.dev.
- **Scope boundary:** the replacement was the only additional source-file edit after the exact three `src/art_intake.js` integration edits. No workflow was manually dispatched or rerun; no secrets, variables, or gates were changed. The downloader gate remains disabled; Step 3 (`media-download.yml`) has not been built. Cloudflare Workers and Pages and DeepSource were still queued at the pre-merge check and were not part of the seven core checks.

---

## 2026-12-04 — Downloader step 2 PR #276 opened; blocked by CodeQL (not merged)

- **PR:** [#276 — Downloader step 2: connect group intake to Art handler](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/276) remains **open and not merged**.
- **Branch / head:** `feat/dl-intake-step2`, exact head `5ea9655362d78d78bd7bfdbe343e134dac4eff54`; the branch was created from `main` SHA `a9d42d63abd8384c06826cccc8964ad5fb12add1`.
- **Commits:** `23d7212e4854c00d7e763a1d8be037ecee30eede` added exactly the three uploaded Step 2 files; `5ea9655362d78d78bd7bfdbe343e134dac4eff54` applied exactly the three requested `src/art_intake.js` integration edits.
- **Pre-PR verification:** all three FIND anchors matched exactly once. Re-read branch verification confirmed the downloader import, awaited group handler, and owner command block; the unchanged `const isArt = ...` line remains immediately after the new owner block. The three uploaded files' blob SHAs match the original uploaded contents.
- **Branch comparison against main:** exactly four changed paths and 2 commits ahead / 0 behind. `src/art_intake.js`: 7 additions / 1 deletion; `src/dl_intake.js`: 236 additions; `tests/dl_intake_check.mjs`: 215 additions; `tests/test_dl_intake.py`: 27 additions. Total PR diff: 485 additions / 1 deletion.
- **Seven core checks on exact head `5ea9655362d78d78bd7bfdbe343e134dac4eff54`: six succeeded, one failed.** Cloud bootstrap checks [run #47322508392](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47322508392) — **success**; Console Playwright smoke [run #47322508525](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47322508525) — **success**; Agent brain checks [run #47322508443](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47322508443) — **success**; Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all **success** in workflow run [#47322503661](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47322503661).
- **CodeQL:** check [#145005592429](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/145005592429) — **failure**, reporting two new high-severity alerts titled `Incomplete URL substring sanitization` in `tests/dl_intake_check.mjs`, at lines 34 and 40. Both refer to `includes("api.github.com")` used for matching mocked GitHub API calls (not production request routing); the scanner recommends validating `new URL(value).hostname === "api.github.com"`. No change was made to the test file because the owner-specified scope required exactly three edits in `src/art_intake.js` and no other changes.
- **External suites:** Cloudflare Workers and Pages and DeepSource were still **queued** at the latest check inspection; they have no success conclusion.
- **Disposition:** PR #276 was deliberately **not merged** because the CodeQL check failed. Therefore no Deploy Worker run was triggered or claimed successful. The two CodeQL findings have not been edited or dismissed.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed. The downloader gate remains disabled; Step 3 (`media-download.yml`) has not been built.

---

## 2026-12-04 — Downloader step 1 PR #275 squash-merged

- **PR:** [#275 — Downloader step 1: link parser (Instagram/TikTok) with tests](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/275) was verified and squash-merged.
- **Branch / baseline:** `feat/dl-links` was created directly from `main` SHA `63b6df9cd1028c523798dcb70f835f24b129f8aa`; final branch head: `4b90f78780df27ac2f03cf02a881092d2dd97abb`.
- **Exact new files re-read from the branch:**
  - `src/dl_links.js` — **5,694 bytes**, blob `efda9936f6437c02ccd7ee95c914e6272b26b46d`.
  - `tests/test_dl_links.py` — **5,150 bytes**, blob `549b20327873e5dd60db4c51dc12c646e82dd356`.
  - Both files use LF line endings and end with a final newline. The branch-vs-main comparison contained exactly these two added paths, **178 additions / 0 deletions**. No other rubika-agent paths changed; specifically `src/worker_entry.js`, `src/index.js`, and all `src/art_*.js` paths were untouched.
- **CI on exact head `4b90f78780df27ac2f03cf02a881092d2dd97abb`: all seven core checks succeeded.**
  - Cloud bootstrap checks [run #47225136840](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47225136840) — **success**. Its unit-test log reports `Ran 837 tests in 17.731s`, `OK (skipped=1)`; the new `test_links (test_dl_links.DownloadLinksTest.test_links)` is explicitly **ok**.
  - Console Playwright smoke [run #47225136841](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47225136841) — **success**.
  - Agent brain checks [run #47225136985](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47225136985) — **success**.
  - CodeQL — **success**; Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all **success** in [run #47225134280](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47225134280).
  - Cloudflare Workers and Pages and DeepSource were still **queued** at the pre-merge check; the owner explicitly allowed these external suites to remain pending.
- **Squash merge commit / resulting main SHA:** `2ce0a1184e6c7aafec71f9bb3fd0e2fdf60ff4b8`. GitHub confirmed PR #275 is closed/merged and `rubika-agent/main` points to this exact SHA.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed. No rubika-agent file outside the two requested additions was edited.

---

## 2026-12-04 — Art safe purge PR #274 squash-merged; Deploy Worker succeeded

- **PR:** [#274 — Art: safe purge of test data (/پاکسازی آزمایشی with confirmation)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/274) was opened from `feat/art-purge`, all required checks passed, and the PR was squash-merged.
- **Branch baseline:** created from `main` SHA `56e4bce89f6a99141ad68ab8411a2ae51b48ed9c`; on that baseline `src/art_intake.js` was exactly **25,303 bytes**. PR #273 was already merged.
- **Exact requested edits:** the five FIND anchors (2 in `src/art_logic.js`, 3 in `src/art_intake.js`) each matched exactly once. No other source paths were edited.
- **Final branch head / pre-merge verification:** `6f2202b0d5e5f6f22af99cb1cde14323aba7dc98`.
  - `src/art_logic.js` — **3,952 bytes**.
  - `src/art_intake.js` — **28,059 bytes**.
  - Diff against the branch base: exactly two files, **38 additions / 1 deletion** (`src/art_intake.js`: 35 additions; `src/art_logic.js`: 3 additions / 1 deletion).
  - `art_purge_yes` occurs exactly **once**, only in the confirmation button definition. The user's correction to the expected count was honored; no code was added to force a second occurrence.
  - Full-file scan of `src/art_intake.js` found **zero** real line breaks inside double-quoted strings and no unclosed double-quoted string. Literal backslash+n escape sequences remained literal.
- **All six core PR checks on exact head `6f2202b0d5e5f6f22af99cb1cde14323aba7dc98` completed successfully:**
  - Cloud bootstrap checks [run #47223506825](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47223506825) — **success**.
  - Console Playwright smoke [run #47223506860](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47223506860) — **success**.
  - CodeQL [check #144671955591](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/144671955591) — **success** (an initial neutral result later updated to success).
  - Analyze (actions), Analyze (javascript-typescript), and Analyze (python) — all **success** in CodeQL workflow run [#47223498849](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47223498849).
  - Agent brain checks were not run for this src-only PR, consistent with the path filter and owner instruction. Cloudflare and DeepSource were allowed to remain pending.
- **Main movement while PR was open:** two automatic `github-actions[bot]` commits advanced `main` to `4bd19829d117f045dcc22c11b63302c841cd1060`; their changes were limited to `artifacts/termux_collection_state.json` and `artifacts/termux_discovery.json`. The current `src/art_intake.js` on main remained **25,303 bytes** and `src/art_logic.js` remained unchanged. GitHub reported the PR `mergeable=true`, `mergeable_state=clean`; no branch sync or rebase was performed.
- **Squash merge commit / resulting main SHA:** `63b6df9cd1028c523798dcb70f835f24b129f8aa`. GitHub confirmed PR #274 closed/merged and `rubika-agent/main` pointed to this SHA.
- **Automatic Deploy Worker:** [Deploy Cloudflare Worker run #47223864611](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47223864611), event `push`, head SHA `63b6df9cd1028c523798dcb70f835f24b129f8aa`, completed with conclusion **success**. The `deploy` job and `Deploy Worker` step both succeeded. Wrangler 4.86.0 reported Worker Version ID `ea86a9c3-e3d9-4c03-ac3a-c242a9e7f5a4`; deployed URL: https://rubika-agent.h98609294.workers.dev.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed. No other `rubika-agent` code paths were edited for this task.

---

## 2026-12-04 — Art IDs / silent quota PR #273 squash-merged; Deploy Worker succeeded

- **PR:** [#273 — Art: silent policy (quota finished notice), /آیدی and /لیست آیدی to owner PV with copyable ids, u0 as target](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/273) was fixed on the same branch, rechecked, and squash-merged.
- **Original branch / previous head:** `feat/art-ids-silent`, previous head `ba1fa9d58c782e7d67b89f46a1d3e8b027bfbacc`.
- **Root cause:** in `src/art_intake.js`, the Art confirmation `await say(...)` statement contained two real line breaks inside open double-quoted JavaScript strings. That made the source syntactically invalid and caused the file to be 25,301 bytes instead of 25,303.
- **Exact repair commit:** `5a8a6167c91ba75d7bebbc3b764ea3f3d41693cb`, created on the same `feat/art-ids-silent` branch. Only the exact three-line statement was replaced by the one-line owner-supplied statement, with the two literal backslash+n sequences preserved.
- **Post-commit re-read and verification:**
  - `src/art_intake.js` — **25,303 bytes**; corrected statement occurs once on one physical line and contains exactly two literal `\\n` sequences.
  - Full-file scan found **zero** line endings inside an unclosed double-quoted string. A local parse check of the module source (with import/export declarations stripped for the function-constructor check) passed.
  - Compared repair commit against previous head: exactly one changed file, `src/art_intake.js`, with **1 addition / 3 deletions**. No other line changed.
  - The other three files remained byte-for-byte unchanged (blob SHAs matched the previous head): `src/art_ids.js` **3,355 bytes**, `src/art_logic.js` **3,843 bytes**, `src/art_group.js` **11,441 bytes**.
- **All six core PR checks on exact repair head `5a8a6167c91ba75d7bebbc3b764ea3f3d41693cb` completed with success:** Cloud bootstrap checks [run #47218707590](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47218707590), Console Playwright smoke [run #47218707583](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47218707583), CodeQL, Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #47218696936](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47218696936). Agent brain checks were not run for this PR, as accepted by the owner.
- **Squash merge commit / resulting main SHA:** `56e4bce89f6a99141ad68ab8411a2ae51b48ed9c`. Post-merge read-only verification confirmed PR #273 is closed and merged, and `rubika-agent/main` points to this exact SHA.
- **Automatic Deploy Worker:** [Deploy Cloudflare Worker run #47219092654](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47219092654), event `push`, head SHA `56e4bce89f6a99141ad68ab8411a2ae51b48ed9c`, completed with conclusion **success**. The `Deploy Worker` step and entire deployment job both succeeded. Wrangler reported Worker version ID `3538f376-adcb-407d-b3b9-2f4b1735a8f4`.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, or gates changed. The only post-PR code change was the requested one-statement repair in `src/art_intake.js`. This entry supersedes the earlier PR #273 note that said it remained unmerged due to the size mismatch.

---

## 2026-12-03 — Art member keypad PR #272 squash-merged; Deploy Worker succeeded

- **PR:** [#272 — Art: member keyboard + / menu, owner group guide, publisher respects pause](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/272) was accepted by the owner, rechecked, and squash-merged. GitHub confirms the PR is closed and merged.
- **Branch / head:** `feat/art-member-keypad`, exact head `a947c5265a5f3cce6874756425726f3f2fb46c4a`; based on `main` SHA `8d864dc79ee777ceb385a46f6bc5e6f07d54b57d`.
- **Final pre-merge recheck:** raw GitHub PR API confirmed `mergeable=true`, `mergeable_state=clean`, and the head SHA had not changed. Exactly four files changed; diff was **82 additions / 4 deletions**:
  - `src/art_intake.js` — **23,902 bytes**; `MEMBER_BUTTONS` occurs **4** times.
  - `src/art_group.js` — **10,737 bytes**; `OWNER_GROUP_GUIDE` occurs **2** times.
  - `agent/source/art_publish.py` — **8,061 bytes**; `publishing_allowed` occurs **2** times.
  - `tests/test_art_publish.py` — **2,542 bytes**.
  The owner explicitly accepted the two apparent differences from the initial expected values: the occurrence count of 2 is correct, and the 2,542-byte test file includes two harmless extra blank lines with unchanged logic. No file was changed during this recheck or merge.
- **All seven core checks on exact head `a947c5265a5f3cce6874756425726f3f2fb46c4a` completed successfully:** Cloud bootstrap checks [run #47106466319](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47106466319), Console Playwright smoke [run #47106466321](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47106466321), Agent brain checks [run #47106466226](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47106466226), CodeQL [check #144253813271](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/144253813271), Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #47106458550](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47106458550). Cloudflare and DeepSource were permitted to remain pending.
- **Squash merge commit / resulting main SHA:** `d0ec1059c02811bad4250dc2528d2f61217bbb29`. Post-merge read-only verification confirmed PR #272 is closed/merged and `rubika-agent/main` points to this exact SHA.
- **Automatic Deploy Worker:** [Deploy Cloudflare Worker run #47107331951](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47107331951), event `push`, head SHA `d0ec1059c02811bad4250dc2528d2f61217bbb29`, completed with conclusion **success**. The `Deploy Worker` step and deployment job both succeeded.
- **Scope boundary:** no workflow was manually dispatched or rerun (including Art publish); no secrets, variables, or gates were changed; no repository files were edited during the recheck/merge. This record updates the prior unmerged status for PR #272.

---

## 2026-12-03 — Art publisher PNG conversion PR #271 squash-merged

- **PR:** [#271 — Art publisher: always publish PNG (inline photo in Rubika)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/271) was verified and squash-merged.
- **Branch / head:** `feat/art-png-output`, final head `451678c765d7837031ca2ceabea6b4b97303dbec`; created from `main` SHA `724f2ee41c69f27339b37ac10775c29530737444`.
- **Exact requested edits:** all seven FIND strings matched exactly once. Only these three files changed:
  - `agent/source/art_publish.py` — **7,120 bytes**
  - `.github/workflows/art-publish.yml` — **1,968 bytes**
  - `tests/test_art_publish.py` — **1,819 bytes**
  Compare against main reported exactly these three paths, 43 additions / 2 deletions, branch 3 commits ahead and 0 behind. PNG conversion call and filename extension were verified; pinned Pillow install and JPEG/WEBP/PNG conversion test were also verified.
- **Verification-count discrepancy:** the user requested the literal text `to_png` exactly 3 times in `agent/source/art_publish.py`. The seven exact replacements produce **2 occurrences** (the function definition and the conversion call); the base file had 0, and none of the specified replacements adds a third occurrence. No extra unrequested reference was added. This discrepancy was disclosed in the PR body. The stated merge gates (all seven core checks green and all three file sizes exact) were satisfied.
- **All seven core PR checks on exact head `451678c765d7837031ca2ceabea6b4b97303dbec` completed with **success**:
  - Cloud bootstrap checks [run #47057891164](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057891164)
  - Agent brain checks [run #47057891142](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057891142)
  - Console Playwright smoke [run #47057891145](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057891145)
  - CodeQL [check #144085984187](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/144085984187) — final conclusion success (initial neutral state later updated)
  - Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #47057887075](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057887075) — all success.
- **External suites:** Cloudflare Workers and Pages and DeepSource remained **queued**, permitted by the owner.
- **Squash merge commit / resulting main SHA:** `6ad046994cd49125cacb6e49cb21297c88773467`. GitHub confirmed PR #271 is closed and merged; post-merge read-only verification confirmed `rubika-agent/main` points to this exact SHA.
- **Scope boundary:** no workflow was manually dispatched or rerun (including the Art publish workflow); no secrets, variables, or gates were changed. No other `rubika-agent` files were changed. Only this record was added to CENTER.

---

## 2026-12-03 — Art commands PR #270 squash-merged; Deploy Worker succeeded

- **PR:** [#270 — Art commands: timed block, unban, member list, /حذف دسترسی, group reply with mention, /راهنما](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/270) was verified and squash-merged.
- **Branch / head:** `feat/art-commands`, final head `4da266b9d2df78850b5c4922a615311f95663349`; created from `main` SHA `edb178f2d3a2e855d99f2a67af351b6a87931617`.
- **Exact scope:** all requested FIND strings (A1, B1–B3, C1–C10) matched exactly once. Re-read from the branch after the three file commits; exact byte sizes: `src/art_logic.js` **3,707 bytes**, `src/art_group.js` **9,450 bytes**, and `src/art_intake.js` **22,144 bytes**. `durationLabel` appears in all three files; `block_until` appears in `src/art_group.js` and `src/art_intake.js`; `GUIDE_WORDS` occurs exactly twice in `src/art_group.js`; Persian literals were intact.
- **Pre-merge diff:** exactly three changed paths: `src/art_group.js` (62 additions, 10 deletions), `src/art_intake.js` (22 additions, 8 deletions), and `src/art_logic.js` (23 additions, 2 deletions). Total **107 additions / 20 deletions**; branch was 3 commits ahead and 0 behind `main`. No other files changed.
- **Automatic PR CI on exact head `4da266b9d2df78850b5c4922a615311f95663349`:** all six core checks completed with **success**:
  - Cloud bootstrap checks [run #47057209717](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057209717) — success.
  - Console Playwright smoke [run #47057209821](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057209821) — success.
  - CodeQL [check #144083708379](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/144083708379) — success (an initial neutral result later updated to success).
  - Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #47057206917](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057206917) — all success.
- **Requested intake test:** `tests/test_art_intake_logic.py` ran inside the Cloud bootstrap `Run unit tests` step; `test_pure_helpers` passed. The full unittest step reported **834 tests, OK (skipped=1)**.
- **Agent brain checks:** not triggered because this PR changes only `src/` paths, excluded by `.github/workflows/brain-ci.yml` path filter; owner explicitly accepts this. Cloudflare Workers and Pages and DeepSource remained **queued**, accepted as non-blocking by the owner.
- **Squash merge commit / resulting main SHA:** `724f2ee41c69f27339b37ac10775c29530737444`. GitHub confirmed PR #270 is closed and merged; post-merge read-only verification confirmed `rubika-agent/main` points to this exact SHA.
- **Automatic deployment:** [Deploy Cloudflare Worker run #47057499213](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47057499213), event `push`, head SHA `724f2ee41c69f27339b37ac10775c29530737444`, completed with conclusion **success**. The `Deploy Worker` step and deployment job both succeeded.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed. No other repository files were changed by this task. Only this record was added to CENTER.

---

## 2026-12-03 — Art group reply-grant PR #269 squash-merged; Deploy Worker succeeded

- **PR:** [#269 — Art: owner reply-grant in the group (pending grant by u0 id)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/269) was rechecked on exact head `ba922e9a79f7dd6284a73924d3d28fcad8e12a1d` and squash-merged. GitHub confirms it is closed and merged.
- **Final pre-merge integrity:** exactly two changed files: `src/art_group.js` (new, **5,863 bytes**) and `src/art_intake.js` (**21,236 bytes**). The diff was 89 additions for the new file and 9 additions / 4 deletions for `src/art_intake.js`; no other file changed. All six required checks on this exact head were completed/success: Cloud bootstrap checks [run #46969867858](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969867858), Console Playwright smoke [run #46969867532](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969867532), CodeQL [check #143781603429](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143781603429), and Analyze (actions), Analyze (python), Analyze (javascript-typescript) in [run #46969856975](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969856975).
- **Agent brain checks:** not triggered because neither `src/art_group.js` nor `src/art_intake.js` matches the paths in `.github/workflows/brain-ci.yml`; owner accepted this path-filter behavior. `brain-ci.yml` was not changed and no workflow was manually dispatched or rerun.
- **Mergeability:** after GitHub initially returned `mergeable=null` / `mergeable_state=unknown`, it was re-polled and explicitly reported `mergeable=true`, `mergeable_state=clean` for this exact head. No rebase or branch sync was performed. At the final compare query current main had moved forward to `c06e9b294c270275e28829e056d2c07725345038`; GitHub compare reported the PR branch as 1 ahead / 34 behind. The existing clean mergeability result was honored.
- **External suites:** Cloudflare Workers and Pages — `queued`; DeepSource — `queued`; accepted as non-blocking by the owner.
- **Squash merge commit / resulting main SHA:** `c78a9735894743e6528deeea302e0f8dd55c7bb8`. Post-merge verification confirmed PR #269 closed/merged and `rubika-agent/main` pointed to this exact SHA.
- **Automatic deployment:** [Deploy Cloudflare Worker run #47053207351](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/47053207351), event `push`, head SHA `c78a9735894743e6528deeea302e0f8dd55c7bb8`, completed with conclusion **success**. The `Deploy Worker` step and entire deployment job both succeeded.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secret, variable, or gate was changed. No rebase/sync occurred. Only this record was added to CENTER.

---

## 2026-12-02 — Art group reply-grant PR #269 opened; required GitHub CI green

- **PR:** [#269 — Art: owner reply-grant in the group (pending grant by u0 id)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/269). Open and unmerged, per owner instruction.
- **Branch / head:** `feat/art-group-grant`, head SHA `ba922e9a79f7dd6284a73924d3d28fcad8e12a1d`; created from `main` SHA `9aa0dce856db7fd21bffb9ac88ef5b7e4f714415`.
- **Exact content verification after re-reading branch:** `src/art_group.js` matches the created blob exactly, is UTF-8/LF, and has a final newline; size **5,863 bytes** (89 lines). `src/art_intake.js` was reconstructed from the base file by applying the five requested FIND/REPLACE edits in order; each FIND occurred exactly once and the resulting text matches the branch file byte-for-byte; size **21,236 bytes** (base size **20,856 bytes**). In `src/art_intake.js`, `handleArtGroup` occurs exactly twice, `export async function grant` once, and `String(member.chat_id).startsWith("u:")` once.
- **Changed paths versus the branch base:** exactly `src/art_group.js` (added, 89 additions, 0 deletions) and `src/art_intake.js` (modified, 9 additions, 4 deletions). Total PR diff: **98 additions, 4 deletions**. No other paths or lines changed.
- **Automatic PR CI on exact head `ba922e9a79f7dd6284a73924d3d28fcad8e12a1d`:** Cloud bootstrap checks [run #46969867858](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969867858) — **success**; Console Playwright smoke [run #46969867532](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969867532) — **success**; CodeQL [check #143781603429](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143781603429) — **success**; Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #46969856975](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46969856975) — all **success**. No core check failed or remained in progress.
- **Agent brain checks:** not triggered; the base `.github/workflows/brain-ci.yml` `pull_request.paths` includes `src/index.js`, `agent/brain/**`, `migrations/**`, `tests/**`, and `.github/workflows/**`, but neither changed `src/art_*.js` path matches. This is path-filter exclusion, not a test failure. No workflow was manually dispatched or rerun; `brain-ci.yml` was not changed.
- **External CI suites:** Cloudflare Workers and Pages — `queued` with zero check runs; DeepSource — `queued` with zero check runs at final inspection.
- **Base movement after PR creation:** current `main` advanced to `84a4afc577cabfeff36acb7278e23bfda8f0f79b`; compared with this new main, the branch is **1 ahead / 2 behind**. The PR's last raw GitHub snapshot reported `mergeable_state=unknown` / `mergeable=null` after main moved. No sync/rebase was performed because the owner requested exactly the specified changes and nothing else.
- **Scope boundary:** PR not merged. No workflows manually run, no secrets/variables/gates changed, and no files in `rubika-agent` beyond the two requested paths were changed. Only this record was added to CENTER.

---

## 2026-12-02 — Art publisher User-Agent PR #268 squash-merged

- **PR:** [#268 — Art publisher: User-Agent header (Cloudflare 403 fix)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/268) was rechecked on the owner-accepted exact head and squash-merged. GitHub confirms the PR is closed and merged.
- **Exact pre-merge head:** `655004327bb7704b9451a9c1888b97a6700db6bc`; base `main` was `034ebac413fd3b8c70da9224d8dafd3a94527746`; PR was mergeable.
- **Changed scope:** exactly one file, `agent/source/art_publish.py`, with exactly 3 additions and 3 deletions (the three requested line replacements). No other `rubika-agent` file changed.
- **All six required core checks on that exact head completed successfully:** Cloud bootstrap checks [run #46962270094](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962270094); Console Playwright smoke [run #46962270197](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962270197); CodeQL [check #143753627532](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143753627532); Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #46962259288](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962259288). No required check remained queued or in progress at merge time.
- **Agent brain checks:** not triggered because `agent/source/art_publish.py` is excluded by the `pull_request.paths` filter in `.github/workflows/brain-ci.yml`; owner explicitly accepted this path-filter exclusion. `brain-ci.yml` was not changed and no workflow was manually dispatched or rerun.
- **External suites:** Cloudflare Workers and Pages — `queued`; DeepSource — `queued`; accepted as non-blocking per owner instruction.
- **Squash merge commit / resulting main SHA:** `6b4713b827ac26a57adec3d338e63b6ac827aeb9`. Post-merge read-only verification confirmed PR #268 closed/merged and `rubika-agent/main` points to this exact SHA.
- **Scope boundary:** no file, secret, variable, or gate was changed in `rubika-agent`; no manual workflow dispatch/rerun occurred. Only this record was added to CENTER.

---

## 2026-12-02 — Art publisher User-Agent PR #268 opened; checks green except brain-ci path filter (not merged)

- **PR:** [#268 — Art publisher: User-Agent header (Cloudflare 403 fix)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/268) remains open and unmerged.
- **Branch / head:** `fix/art-publish-user-agent`, head SHA `655004327bb7704b9451a9c1888b97a6700db6bc`; created from `main` SHA `034ebac413fd3b8c70da9224d8dafd3a94527746`.
- **Scope verification:** exactly one changed path versus the PR base, `agent/source/art_publish.py`; exactly 3 additions and 3 deletions (the three requested line replacements only). Re-read from branch: exact expected content; `rubika-agent-brain/1.0` occurs exactly 3 times.
- **Core CI on exact head (automatic PR event only):** Cloud bootstrap checks [run #46962270094](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962270094) — **success**; Console Playwright smoke [run #46962270197](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962270197) — **success**; CodeQL [check #143753627532](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143753627532) — **success**; Analyze (actions), Analyze (python), and Analyze (javascript-typescript) in [run #46962259288](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46962259288) — all **success**.
- **Agent brain checks:** not triggered; no check run exists for this PR. Verified base `.github/workflows/brain-ci.yml` `pull_request.paths` does not include `agent/source/**` or `agent/source/art_publish.py` (it includes `src/index.js`, `agent/brain/**`, `migrations/**`, `tests/**`, and `.github/workflows/**`). This is path-filter exclusion, not a test failure. No manual dispatch was used or authorized.
- **External suites:** Cloudflare Workers and Pages — `queued`; DeepSource — `queued`; accepted as non-blocking per owner instruction.
- **Merge decision:** **not merged** because the required Agent brain checks are absent; therefore not all seven core checks are green. No merge commit SHA exists.
- **Scope boundary:** no workflow was manually dispatched or rerun; no secrets, variables, gates, other `rubika-agent` files, D1 data, or Rubika messages/actions were changed. Only this record was added to CENTER.

---

## 2026-12-02 — Art A4 publisher PR #267 squash-merged

- **PR:** [#267 — Art A4 publisher: re-upload approved art to MAIN (gate closed)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/267) was rechecked immediately before merge and squash-merged. GitHub confirms the PR is closed and merged.
- **Pre-merge verification on exact head:** `510e965daec54164f601785a3c59ac4b001560dd`; exactly three added files: `agent/source/art_publish.py`, `tests/test_art_publish.py`, and `.github/workflows/art-publish.yml`. PR was `mergeable=true`, `mergeable_state=clean`.
- **All seven primary checks on that exact head completed successfully:** Cloud bootstrap checks, Console Playwright smoke, Agent brain checks, CodeQL, Analyze (actions), Analyze (python), and Analyze (javascript-typescript). Cloudflare Workers and Pages and DeepSource were still `queued`, accepted by the owner; they were not treated as blockers. No failing or in-progress primary check remained at merge time.
- **Squash merge commit / resulting main SHA:** `9efa7eb293d5e6a0c118c613a1e938a8f83b21d6`. Post-merge read-only verification confirmed `rubika-agent/main` points to this exact SHA.
- **Scope:** only the approved PR was squash-merged. No repository file, secret, variable, or gate was changed by this merge action. No workflow was manually dispatched or rerun; the new Art publish workflow was not manually run. Cloudflare and DeepSource PR suites were left pending as permitted by the owner.

---

## 2026-12-02 — Art A4 publisher PR #267 opened; all seven primary CI checks passed

- **PR:** [#267 — Art A4 publisher: re-upload approved art to MAIN (gate closed)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/267). Open, mergeable, and **not merged** at final inspection.
- **Branch:** `feat/art-a4-publisher`, created from `main` SHA `a59481dcc3ede4c7e7a4256fd896ff5c76347ff1`.
- **Commit / head SHA:** `510e965daec54164f601785a3c59ac4b001560dd`; one commit ahead, zero behind the base.
- **Exactly three new files, verified by re-reading from the branch and comparing Git blob SHAs:**
  - `agent/source/art_publish.py` — added, **6,159 bytes** (145 additions).
  - `tests/test_art_publish.py` — added, **1,280 bytes** (32 additions).
  - `.github/workflows/art-publish.yml` — added, **1,879 bytes** (55 additions).
  - Total: **232 insertions, 0 deletions**; no existing file changed.
- **Byte/text verification:** all three fetched branch files match the recorded blob SHAs exactly; all use LF and have a final newline. The Persian and fancy-Unicode caption literals (title, ornament, art-credit line, channel line, emblem, reaction line, wallpaper title) were checked exactly against the supplied strings and are intact. The three target paths were confirmed absent on base `main` before creation.
- **Automatic PR CI on exact head `510e965daec54164f601785a3c59ac4b001560dd` (no workflow manually dispatched or rerun):**
  - `checks` / Cloud bootstrap checks [#46959919810](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46959919810) — **success**.
  - `console-browser-smoke` / Console Playwright smoke [#46959919965](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46959919965) — **success**.
  - `brain-tests` / Agent brain checks [#46959919880](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46959919880) — **success**.
  - CodeQL — **success** (final Check Run conclusion; an earlier transient `neutral` state later updated to `success`).
  - Analyze (actions) — **success**.
  - Analyze (python) — **success**.
  - Analyze (javascript-typescript) — **success**.
  - Cloudflare Workers and Pages — **queued**, no conclusion/check run at final inspection.
  - DeepSource — **queued**, no conclusion/check run at final inspection.
- **Workflow scope:** PR-triggered GitHub Actions checks ran automatically. No workflow was manually dispatched or rerun. The newly added Art publish workflow itself was not manually run. No secrets, variables, gates, or other repository files were changed.
- **Merge:** not merged, per owner instruction. PR remained open and mergeable at final verification.

---

## 2026-12-02 — Art A4 worker PR #266 squash-merged; Deploy Worker succeeded

- **PR:** [#266 — Art A4 worker: publish API, PV cleanup, anti-spam, approve without credit](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/266) was rechecked immediately before merge. Exact head SHA `84be19fa4d8450bbbe3a76a9f00afe02303d5edb`; exactly three changed paths (`src/art_api.js`, `src/worker_entry.js`, `src/art_intake.js`); GitHub reported `mergeable=true`, `mergeable_state=clean`.
- **Checks accepted before merge on that exact head:** `checks`, `console-browser-smoke`, CodeQL, Analyze (actions), Analyze (python), and Analyze (javascript-typescript) were all `completed/success`. Cloudflare Workers and Pages and DeepSource were still `queued`, which the owner explicitly allowed. `brain-tests` was not triggered because the PR paths do not match the base `.github/workflows/brain-ci.yml` path filters; the owner accepted this path-filter behavior.
- **Squash merge commit / resulting main SHA:** `a59481dcc3ede4c7e7a4256fd896ff5c76347ff1`. GitHub confirmed PR #266 is closed and merged; post-merge read-only verification confirmed `rubika-agent/main` points to the exact same SHA.
- **Automatic Deploy Worker:** [run #46959261074 — Deploy Cloudflare Worker](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46959261074), event `push`, head SHA `a59481dcc3ede4c7e7a4256fd896ff5c76347ff1`, final status `completed`, conclusion **success**. The deployment job completed successfully.
- **Scope:** squash merge only. No file, secret, variable, gate, or workflow configuration was changed during this merge task. No workflow was manually dispatched or rerun; only the automatic push-triggered Deploy Worker and other GitHub automatic push workflows were observed. Cloudflare/DeepSource PR checks were not made merge prerequisites by owner instruction.

---

## 2026-12-02 — Art A4 worker PR #266 opened; six primary checks green

- **PR:** [#266 — Art A4 worker: publish API, PV cleanup, anti-spam, approve without credit](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/266). Open, mergeable, and **not merged** at final inspection.
- **Branch:** `feat/art-a4-worker`, created from `main` SHA `96d9773e46bac2b858243792ec40973a0bdc8312`.
- **Commit / head SHA:** `84be19fa4d8450bbbe3a76a9f00afe02303d5edb`; one commit ahead, zero behind the base.
- **Changed files — exactly three; GitHub compare and commit diff agree:**
  - `src/art_api.js` — added, **4,997 bytes** (78 additions).
  - `src/worker_entry.js` — modified, **1,053 bytes** (7 additions, 1 deletion).
  - `src/art_intake.js` — modified, **20,856 bytes** (42 additions, 11 deletions; prior size 18,470 bytes).
  - Total diff: **127 insertions, 12 deletions**. No other paths changed.
- **Exactness verification:** all 13 requested FIND strings occurred exactly once in order before replacement. The three files were fetched again from `feat/art-a4-worker`; their Git blob SHAs exactly match the created blobs. All three are LF with a final newline. The intake file has `export async function ensureTables` exactly once and `art_nc_` exactly once; the Regex contains `art_(g|b|ok|no|nc)_`. The commit patch confirms no changed lines outside the requested replacements; EDIT 11 only updates the Regex.
- **Automatic PR checks on the exact head (no manual workflow dispatch or rerun):**
  - `checks` — **success** (Cloud bootstrap checks run [#46958128473](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46958128473)).
  - `console-browser-smoke` — **success** (run [#46958128395](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46958128395)).
  - CodeQL — **success**.
  - Analyze (actions), Analyze (python), Analyze (javascript-typescript) — all **success**.
  - Cloudflare Workers and Pages — **queued**, no conclusion/check run at final inspection.
  - DeepSource — **queued**, no conclusion/check run at final inspection.
  - `brain-tests` — not triggered: the base `.github/workflows/brain-ci.yml` PR path filters include `src/index.js`, `agent/brain/**`, `migrations/**`, `tests/**`, and `.github/workflows/**`; all three PR paths are outside those filters. This is path-filter exclusion, not a failed check.
- **Scope:** PR remains open; no merge or deployment. Only GitHub's automatic pull-request checks were observed. No workflow was manually run, dispatched, or rerun. No secrets, variables, gates, workflow files, D1 data, or Rubika messages/publishing actions were changed as part of this task. Only this record was added to CENTER.

---

## 2026-12-02 — PR #265 squash-merged; Deploy Worker succeeded

- **PR:** [#265 — Art intake: forward fallback for owner preview](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/265) was rechecked immediately before merge and then squash-merged. GitHub confirms the PR is closed and merged.
- **Pre-merge verification:** exact head SHA `31d71f4b142ab96970da4cf59a002d036cf85aa4`; exactly one changed path, `src/art_intake.js`; `mergeable=true` and `mergeable_state=clean`.
- **Checks on the exact PR head:** `checks`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (python)`, and `Analyze (javascript-typescript)` all completed with `success`. `brain-tests` was not created because `src/art_intake.js` is outside the path filters in `.github/workflows/brain-ci.yml`. The owner explicitly accepted this path-filter behavior (not a failed check), noting that brain-tests passed on PR #264. No workflow file was changed.
- **Squash merge commit / resulting main SHA:** `967eb8d771f4d19acd0f679962b789793662f5af`. Post-merge read-only verification confirmed `rubika-agent/main` points to this exact SHA.
- **Automatic Deploy Worker:** [run #46915855510 — Deploy Cloudflare Worker](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46915855510), event `push`, head SHA `967eb8d771f4d19acd0f679962b789793662f5af`, final status `completed`, conclusion **success**. The `Deploy Worker` step and entire deployment job both completed successfully.
- **Workflow scope:** only GitHub's automatic push-triggered runs were observed; no workflow was manually dispatched or rerun. No source file, workflow, secret, variable, gate, or D1 data was changed. Only this status entry was added to CENTER. No Rubika message or publishing action occurred.

---

## 2026-12-02 — PR #265 rechecked; merge blocked because brain-tests is path-filtered out

- **PR:** [#265 — Art intake: forward fallback for owner preview](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/265), still open and unmerged.
- **Head SHA:** `31d71f4b142ab96970da4cf59a002d036cf85aa4` — exact expected SHA.
- **Changed files:** exactly one, `src/art_intake.js`.
- **Mergeability:** GitHub reports `mergeable=true`, `mergeable_state=clean`, no conflicts.
- **Check results on that head:**
  - `checks` — success.
  - `console-browser-smoke` — success.
  - `CodeQL` — success.
  - `Analyze (actions)` — success.
  - `Analyze (python)` — success.
  - `Analyze (javascript-typescript)` — success.
  - **`brain-tests` — missing; no matching check run or workflow run exists for this head.**
- **Verified reason for missing brain-tests:** current `.github/workflows/brain-ci.yml` has `pull_request.paths` limited to `src/index.js`, `agent/brain/**`, `migrations/**`, `tests/**`, and `.github/workflows/**`. The PR changes only `src/art_intake.js`, which is not included by those filters. Therefore GitHub path-filtered the Brain workflow and did not create a `brain-tests` result for this PR.
- **Decision:** do **not** merge PR #265 because the owner explicitly required a green `brain-tests` check and instructed not to merge if it is missing. PR remains open; no merge SHA and no Deploy Worker run exist for this PR.
- **Scope:** no workflow manually dispatched or rerun; no source files, secrets, variables, gates, quiz/theory gates, or D1 data changed. Only this status note was added to CENTER.

---

## 2026-12-02 — Art preview forwarding fallback PR #265 opened; CI passed

- **PR:** [#265 — Art intake: forward fallback for owner preview](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/265). Open, mergeable, and not merged.
- **Branch:** `fix/art-preview-forward`, created from `main` SHA `0e4ad210ea47fe62a7cb0278a05178a6444e9327`.
- **Commit / head SHA:** `31d71f4b142ab96970da4cf59a002d036cf85aa4`.
- **Scope verification:** branch is one commit ahead of current main and exactly one changed path: `src/art_intake.js` (13 additions, 9 deletions). No other file differs.
- **Exact edit validation:** only the requested block in `handleMember` was replaced. GitHub commit diff shows the full replacement and no surrounding-line changes. File was fetched again from the committed branch as base64 and validated after UTF-8 round-trip.
- **File size:** `18,470` bytes (about 18.5 KB); old file was `17,755` bytes.
- **Text and newline checks:** `forwardMessage` appears exactly once; final newline preserved; file retains LF endings (no CRLF).
- **CI on exact head:** all six triggered GitHub check runs completed with `success`:
  - `checks` — success.
  - `console-browser-smoke` — success.
  - `CodeQL` — success.
  - `Analyze (actions)` — success.
  - `Analyze (python)` — success.
  - `Analyze (javascript-typescript)` — success.
- **External check suites:** Cloudflare Workers and Pages — `queued`; DeepSource — `queued` at final inspection.
- **Workflow scope:** normal automatic `pull_request` checks only (Cloud bootstrap #46914754772, Console Playwright smoke #46914754795, PR #265 Analyze #46914746221). No workflow was manually dispatched or rerun.
- **Merge:** not merged, per owner instruction. No secrets, variables, gates, quiz/theory gates, or other files were changed.
- **Next step:** PR #265 is ready for owner review; do not merge or rerun workflows unless explicitly authorized.

---

## 2026-12-02 — Art Intake A1-A3 PR #264 squash-merged and deployed successfully

- **PR:** [#264 — Art intake A1-A3: member PV submissions, owner quota and review](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/264), closed as merged at `2026-12-02T15:14:17Z`.
- **Pre-merge revalidation:** head SHA still exactly `d75e15fe59b0e1370f3d94fd97f939ed7a71ee0b`; exactly five changed paths; GitHub reported `mergeable=true` and `mergeable_state=clean`.
- **Exact changed paths:** `src/art_intake.js`, `src/art_logic.js`, `src/worker_entry.js`, `tests/test_art_intake_logic.py`, `wrangler.jsonc`. Read-only comparison reconfirmed only `wrangler.jsonc`'s `main` setting changed to `src/worker_entry.js`.
- **All 7 primary checks green at revalidation:** `brain-tests`, `checks`, `console-browser-smoke`, `CodeQL`, `Analyze (actions)`, `Analyze (python)`, `Analyze (javascript-typescript)`. Cloudflare Workers and Pages and DeepSource were queued and permitted by the owner.
- **Squash merge commit / resulting main SHA:** `3f36265acae209ec126bbe8b3c497c383d3ed2c2`. Post-merge verification confirmed `rubika-agent/main` points to this exact SHA.
- **Automatic Deploy Worker run:** [#46912121738 — Deploy Cloudflare Worker](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46912121738), event `push`, head SHA `3f36265acae209ec126bbe8b3c497c383d3ed2c2`, final status `completed`, conclusion **success**. The `Deploy Worker` step and entire deployment job both succeeded.
- **Other automatic push runs:** Console Playwright smoke #46912121904 and Cloud bootstrap checks #46912121814 were also started by GitHub on push; this task did not manually dispatch or rerun any workflow.
- **Scope:** no file, secret, variable, gate, quiz/theory gate, or D1 setting was changed as part of this merge operation.

---

## 2026-12-02 — Art Intake A1-A3 PR #264 opened; all seven primary CI checks passed

- **PR:** [#264 — Art intake A1-A3: member PV submissions, owner quota and review](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/264). Confirmed open, mergeable, and not merged.
- **Source branch:** `feat/art-intake-a1-a3-2026-12-02`.
- **Head SHA:** `d75e15fe59b0e1370f3d94fd97f939ed7a71ee0b`.
- **Base:** `main` at `99261bf917def5d736c9403297c0a217088b6d62` when PR #264 was opened.
- **Changed paths verified by GitHub compare and PR file listing — exactly five:**
  - `src/art_intake.js`
  - `src/art_logic.js`
  - `src/worker_entry.js`
  - `tests/test_art_intake_logic.py`
  - `wrangler.jsonc`
- **Wrangler validation:** read-only line comparison confirms the only difference from `main` is `main: src/index.js` → `main: src/worker_entry.js`.
- **Earlier extra file:** `wrangler.jsonc.txt` was deleted by the owner from this same branch in commit `d75e15fe59b0e1370f3d94fd97f939ed7a71ee0b`; it is not part of the final PR diff.
- **Primary CI on exact PR head:** all 7 checks completed successfully:
  - `brain-tests` — success.
  - `checks` — success.
  - `console-browser-smoke` — success.
  - `CodeQL` — success.
  - `Analyze (actions)` — success.
  - `Analyze (python)` — success.
  - `Analyze (javascript-typescript)` — success.
- **External check suites:** Cloudflare Workers and Pages — `queued`; DeepSource — `queued` at final inspection.
- **Workflow scope:** PR creation automatically started the normal `pull_request` checks (Cloud bootstrap checks run #46911243617 — success; Console Playwright smoke #46911243818 — success; Agent brain checks #46911243719 — success; CodeQL/Analyze run #46911227961 — success). No workflow was manually dispatched or rerun.
- **Merge:** not merged, per owner instruction. No files in `rubika-agent` were changed by this task; no branch created; no secrets, variables, gates, quiz/theory gates, or D1 data changed.
- **Next step:** PR #264 is ready for owner review. Do not open a duplicate PR, merge it, or rerun workflows unless explicitly authorized.

---

## 2026-12-02 — Art Intake branch rechecked; PR blocked by extra root file

- **Source repo / branch:** `hosseinasgari898989-dev/rubika-agent`, `feat/art-intake-a1-a3-2026-12-02`.
- **Branch head:** `a22c5b0c74dca7fd3099fd3cafa3dcf032701152` (owner's GitHub web upload commit, message `Add files via upload`).
- **Main at check:** `99261bf917def5d736c9403297c0a217088b6d62`. The branch diverges from current main (6 commits ahead, 14 behind; merge base `4e1ae65bec02d37258b1249939f84f2469f4485c`).
- **Compared changed paths:** exactly six, not the required five:
  - `src/art_intake.js` — added
  - `src/art_logic.js` — added
  - `src/worker_entry.js` — added
  - `tests/test_art_intake_logic.py` — added
  - `wrangler.jsonc` — modified
  - **Unexpected:** `wrangler.jsonc.txt` — added at repository root; this is an extra file and duplicates the old config with `main: src/index.js`.
- **Wrangler verification:** read-only comparison of branch `wrangler.jsonc` against current `main` confirms only `main` changes, from `src/index.js` to `src/worker_entry.js`; every other displayed setting is unchanged.
- **PR:** no PR exists for this head/branch. **Not opened** because the required exact-five-file condition is false and the owner explicitly prohibited file edits. No source branch file was changed and no new branch was created.
- **CI / merge / deploy:** no PR CI exists to wait for; no merge or Deploy Worker run. No workflow was manually dispatched or run.
- **Required owner action before retry:** remove the unintended root file `wrangler.jsonc.txt` from this same branch (without changing `wrangler.jsonc` or the four intended source/test files), then ask for a fresh verification. Do not create another branch.
- **Scope:** this task only read GitHub branch/config state and updated this CENTER record. No secrets, variables, gates, quiz/theory gates, or other workflow settings were touched.

---

## 2026-12-02 — Art Intake A1-A3 prepared; exact-file commit blocked

- **Source repo:** `hosseinasgari898989-dev/rubika-agent`.
- **State checked first:** this note was added after reading the current `CENTER/CURRENT.md`.
- **Feature branch:** [`feat/art-intake-a1-a3-2026-12-02`](https://github.com/hosseinasgari898989-dev/rubika-agent/tree/feat/art-intake-a1-a3-2026-12-02) was created from `main` SHA `4e1ae65bec02d37258b1249939f84f2469f4485c`. Read-only verification confirms the branch still points to that exact base; no commit or file change is present on the branch. `main` was not changed.
- **PR:** no Art Intake PR was found before work began, and no new PR was opened. This is intentional: the five-file change could not be transferred and verified in full.
- **Owner-supplied files and locally verified Git blob SHA-1s (raw mounted bytes):**
  - `src/art_intake.js` — 17,755 bytes — `27c0e8304ea5f5501ba9f7a13b6905a8ecdfabb4`
  - `src/art_logic.js` — 2,747 bytes — `101b3a440052f023d34d51cbb0791a062009ec38`
  - `src/worker_entry.js` — 814 bytes — `86ec681e9c708d5494a78ecd77464947670748c1`
  - `wrangler.jsonc` — 668 bytes — `96d7e36ed0311773811ddde493b671e853e69018`
  - `tests/test_art_intake_logic.py` — 2,523 bytes — `5147778454bbf8f56d6a726b27c3f4979db2cfba`
- **Local validation:** uploaded JS files pass `node --check`; `ArtIntakeLogicTest.test_pure_helpers` passes locally; `wrangler.jsonc` parses as valid JSON. The uploaded config changes only the `main` property from `src/index.js` to `src/worker_entry.js`.
- **Blocker:** the GitHub file-write interface accepts text/base64 payloads, while the available file-reading extraction can normalize whitespace. A byte-exact Base64 relay for the 17,755-byte `art_intake.js` did not pass length/integrity verification. It was not added to a Git tree. No partial four-file commit or PR was made because the owner requires exactly these five files and no code edits.
- **CI / merge / deploy:** no PR means no PR CI, no merge SHA, and no Deploy Worker run ID. No workflow was manually dispatched, rerun, or otherwise started by this task.
- **Scope:** no uploaded source file was edited; no secrets, variables, gates, quiz/theory gates, channel destinations, or D1 data were changed.

---

## 2026-12-02 — PR #263 squash-merged; Deploy Worker not started

- **PR #263:** [Source posts: in-game theories, character stories and chapter plots from the wiki](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/263) was squash-merged after verifying the owner-approved head `d93f438e7e819fa63eca1984cf7cbe1d2d019d74`. GitHub reports the PR closed and merged.
- **Merge / main SHA:** `8e1df3dea78b3f1797eee3a93a63678287ee5105`. Post-merge verification confirmed `rubika-agent/main` points to the same SHA.
- **CI accepted at merge:** `brain-tests`, `checks`, `console-browser-smoke`, CodeQL, Analyze (actions), Analyze (python), and Analyze (javascript-typescript) were successful. Cloudflare Workers and Pages and DeepSource were still pending and were explicitly accepted by the owner; no waiting was performed.
- **Deploy Worker:** **Not started; no Deploy Worker run was returned** for merge SHA `8e1df3dea78b3f1797eee3a93a63678287ee5105`. The post-merge push-run query returned only Console Playwright smoke [#46852322177](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46852322177) and Cloud bootstrap checks [#46852322404](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46852322404), both automatic push-triggered runs (in progress at inspection). The current `.github/workflows/deploy-worker.yml` push path filters are limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; PR #263 changed only `agent/source/theory_text.py`, `agent/source/wiki_text.py`, and `tests/test_source_theory_publish.py`, so Deploy Worker was not expected to trigger.
- **Scope:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed.

---

## 2026-12-02 — Source lore posts task blocked at exact-file transfer

- **Requested branch:** `rubika-agent/feat/source-lore-posts` was created from `main` at `48dd98e44605cd4b2e274f7c28e17a6ab34ce9c5`.
- **File integrity checkpoint:** the prepared `agent/source/wiki_text.py` Git blob matched its locally computed source blob SHA `915f6628e550963319f6b63245ec54817c230bae`. Transfer verification for `agent/source/theory_text.py` did not match its expected blob SHA, so it was rejected. `tests/test_source_theory_publish.py` was not committed or added to a tree.
- **Outcome:** no commit and no PR were created; the feature branch remains at its original `main` base. Existing source paths and `main` were not modified. The remaining two source files need byte-exact attachment transfer before proceeding.
- **Scope:** no workflow was manually dispatched or run; no secrets, variables, or gates were changed.

---

## 2026-12-02 — PR #261 squash-merged; Deploy Worker not started

- **PR #261:** [Source theories: stricter grounded prompt, shorter posts](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/261) was squash-merged after verifying the owner-approved head `5a135979664d6c4d003563d6fca8e25345c5103f`. GitHub reports the PR closed and merged.
- **Merge / main SHA:** `2dd5884e899a0b719b60373d548a5f98d5a36f8f`. Read-only post-merge verification confirmed `rubika-agent/main` points to the same SHA.
- **CI accepted at merge:** `brain-tests`, `checks`, `console-browser-smoke`, CodeQL, and Analyze (actions/python/javascript-typescript) were successful. Cloudflare Workers and Pages and DeepSource were still pending and were explicitly accepted by the owner; no waiting was performed.
- **Deploy Worker:** **Not started; no Deploy Worker run exists** for merge SHA `2dd5884e899a0b719b60373d548a5f98d5a36f8f` in the post-merge Actions push-run query. The only push run returned was Console Playwright smoke [#46813585027](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46813585027) (queued at inspection). The current `.github/workflows/deploy-worker.yml` push path filters are limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; PR #261 changed only `agent/source/theory_text.py` and `tests/test_source_theory_publish.py`, so Deploy Worker was not expected to trigger.
- **Scope:** no workflow was manually dispatched or rerun; no secrets, variables, or gates were changed.

---

## 2026-12-02 — Source theory prompt grounding PR #261 opened; CI recorded

- **Branch:** `rubika-agent/fix/source-theory-prompt-grounding`, created from `main` at `e762c26f3e22a602c23030dbb3d2b05e1f4f5118` (the main head immediately before branch creation).
- **Commit / head:** `5a135979664d6c4d003563d6fca8e25345c5103f`. Commit changed exactly `agent/source/theory_text.py` and `tests/test_source_theory_publish.py`. Each Git blob SHA was verified against the raw uploaded file bytes: theory_text.py `da07061c1b88aba8f08ed2553cff11c5757fe8c9`; test_source_theory_publish.py `e7cbd4f632c143ced0c0cac41840361d9a1a0a9a`.
- **PR #261:** [Source theories: stricter grounded prompt, shorter posts](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/261) — base `main`; **open, not merged** at final check. Head remained `5a135979664d6c4d003563d6fca8e25345c5103f`.
- **Automatic PR CI on this head (no manual workflow dispatch or rerun):**
  - `brain-tests` [#46813100233](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46813100233) — **success**.
  - `checks` [#46813100266](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46813100266) — **success**.
  - `console-browser-smoke` [#46813100246](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46813100246) — **success**.
  - CodeQL [#143228204470](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143228204470) — **success**.
  - Analyze (actions), Analyze (python), Analyze (javascript-typescript) in [#46813097143](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46813097143) — **success** (all three jobs).
  - Cloudflare Workers and Pages — **pending** (`queued`, zero check runs); DeepSource — **pending** (`queued`, zero check runs).
- **Scope:** PR not merged. No workflows were manually dispatched or rerun. No secrets, variables, gates, pins, or channel destinations changed; no Rubika message or publishing action occurred.

---

## 2026-12-02 — PR #260 squash-merged; Deploy Worker not started

- **PR #260:** [Source theories: wiki-grounded Persian theory/trivia auto-publisher (gate closed)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/260) was squash-merged after verifying the owner-approved head `1b1428598064f132d186718e37281915a3aa99ec` and the successful GitHub checks. Cloudflare Workers and Pages and DeepSource were still queued and explicitly accepted as pending by the owner.
- **Merge / main SHA:** `e762c26f3e22a602c23030dbb3d2b05e1f4f5118`. Post-merge verification confirmed PR #260 closed/merged and `rubika-agent/main` points to the same SHA.
- **Deploy Worker:** **Not started; no run exists** for merge SHA `e762c26f3e22a602c23030dbb3d2b05e1f4f5118`. The merged files were exactly `.github/workflows/source-theory-publish.yml`, `agent/source/theory_publish.py`, `agent/source/theory_text.py`, `agent/source/wiki_text.py`, and `tests/test_source_theory_publish.py`. The current `.github/workflows/deploy-worker.yml` push path filters are limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`; none of the merged paths match. A read-only Actions runs query for this merge SHA and `event=push` returned no runs.
- **Scope:** no workflow was manually dispatched or run; no secrets, variables, gates, pins, or channel destinations changed; no Rubika message or publishing action occurred.

---

## 2026-12-02 — Source theory auto-publish PR #260 opened; CI recorded

- **Branch:** `rubika-agent/feat/source-theory-auto-publish`, created from `main` at `4181677dfd5cf537147b2622b7b1fa0530021e8d`.
- **Commit / head:** `1b1428598064f132d186718e37281915a3aa99ec` — one commit containing exactly the five requested paths. All five committed Git blob SHAs were re-fetched from the feature branch and matched the uploaded originals; the five-path diff was verified with no additional changed paths.
- **PR #260:** [Source theories: wiki-grounded Persian theory/trivia auto-publisher (gate closed)](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/260) — base `main`; **open, not merged** at final check.
- **Automatic PR checks on head `1b1428598064f132d186718e37281915a3aa99ec` (no manual dispatch or rerun):**
  - `brain-tests` [#46809477936](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46809477936) — **success**.
  - `checks` [#46809478063](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46809478063) — **success**.
  - `console-browser-smoke` [#46809477911](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46809477911) — **success**.
  - CodeQL [#143216002272](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/143216002272) — **success**.
  - Analyze (actions), Analyze (python), Analyze (javascript-typescript) in [#46809474355](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46809474355) — **success** (all three jobs).
  - Cloudflare Workers and Pages — **pending** (`queued`, zero check runs); DeepSource — **pending** (`queued`, zero check runs).
- **Scope:** no merge; no workflow manually dispatched or rerun; no secrets, variables, gates, pins, or channel destinations changed; no Rubika message or publishing action performed.
 
---

## 2026-12-01 — PR #259 squash-merged; Deploy Worker not triggered

- **Pre-merge state:** Read this file first. PR #259 was open, clean/mergeable, and its head exactly matched the owner-specified `339014fe3ff186ab93a142d10e1ee903872cebab`. The owner approved merging with Cloudflare Workers and Pages and DeepSource still queued; all requested GitHub Actions/CodeQL/Analyze checks were success.
- **Merge:** PR [#259](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/259) was successfully **squash-merged**. Merge SHA: `f32476d390a96f397f0dcb305be99949ddb5f20a`. Immediate post-merge verification confirmed PR closed/merged and `rubika-agent/main` pointed to the same SHA. A later read-only check found `main` had advanced to `76db323ed564beb45c34f31075b1beeecec8b643` through two independent `github-actions[bot]` commits: `87a94f4c02b4efa5f387d59573987a111146d098` changed only `artifacts/termux_discovery.json`, and `76db323ed564beb45c34f31075b1beeecec8b643` changed only `artifacts/termux_collection_state.json`. No owner/source-code commit was made after the merge.
- **Deploy Worker:** **Not triggered; no run ID and no conclusion exist** for merge SHA `f32476d390a96f397f0dcb305be99949ddb5f20a`. Verified current `.github/workflows/deploy-worker.yml` push path filters: `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`. PR #259 changed only `agent/source/quiz_publish.py`, `agent/source/quiz_templates.py`, `tests/test_source_quiz_norm.py`, and `tests/test_source_quiz_publish.py`; none match those filters. No manual dispatch or rerun was performed.
- **Other automatic push workflows:** Cloud bootstrap checks, Console Playwright smoke, CodeQL, and Pages build/deployment were automatically queued on the merge SHA. These were not manually started; this task did not wait for them or run any other workflow.
- **Scope boundary:** no secrets, variables, gates, pins, or destinations were changed. No Rubika message, D1 write, publishing action, manual workflow dispatch, or rerun occurred.

---

## 2026-12-01 — PR #258 squash-merged; Deploy Worker not triggered

- Read `CENTER/CURRENT.md` before acting. Owner explicitly approved merging while the two optional external checks remained queued, with the pre-merge requirement that all GitHub Actions checks and CodeQL were green and the PR head had not moved.
- **Pre-merge verification:** PR #258 head was exactly `6840e35623069f04581e911eef8f7351838fba40`. Cloud bootstrap checks #46677233339, Agent brain checks #46677233197, Console Playwright smoke #46677233249, CodeQL, Analyze (actions), Analyze (javascript-typescript), and Analyze (python) were all completed with **success**. Cloudflare Workers and Pages (`queued`, zero check runs) and DeepSource (`queued`, zero check runs) remained pending and were accepted under the owner's explicit approval.
- **Merge:** PR #258 was successfully **squash-merged**. Merge SHA: `f6d676a6e6ad43b504ce316e1e6b14cf381f0314`. Post-merge verification confirmed PR closed/merged and `main` points to the same SHA.
- **Deploy Worker:** **Did not run / no matching run observed** for merge SHA `f6d676a6e6ad43b504ce316e1e6b14cf381f0314`. The current `.github/workflows/deploy-worker.yml` push trigger is limited to changes under `src/**`, `wrangler.jsonc`, or that deploy workflow file. PR #258 changed only `agent/source/quiz_publish.py`, `tests/test_source_quiz_publish.py`, and `.github/workflows/source-quiz-publish.yml`, so none of its changed paths trigger Deploy Worker. No workflow was manually run or dispatched.
- **Other automatic push runs observed on the merge SHA:** Cloud bootstrap checks #46681745736 — `in_progress`; Console Playwright smoke #46681745788 — `in_progress`; CodeQL dynamic run #46681745123 — `in_progress`; Pages build/deployment #46681744631 — `success`. These were automatically triggered by the merge; no manual rerun occurred.
- **Scope boundary:** no secrets, variables, gates, pins, or destinations were changed; no Rubika message was sent; no workflow was manually dispatched or run.

---

## 2026-12-01 — PR #258 held; two external checks still queued

- Read `CENTER/CURRENT.md` before acting. Rechecked PR #258 on `rubika-agent`; its head is still `6840e35623069f04581e911eef8f7351838fba40`, state **open**, `merged=false`, and GitHub reports `mergeable_state=clean`.
- **Completed successfully:** Cloud bootstrap checks #46677233339; Agent brain checks #46677233197; Console Playwright smoke #46677233249; CodeQL; Analyze (actions); Analyze (javascript-typescript); Analyze (python).
- **Still pending at latest inspection:** Cloudflare Workers and Pages check suite `126243082298` — `queued`, zero check runs; DeepSource check suite `126243083413` — `queued`, zero check runs. Neither suite has a conclusion.
- **Decision:** Did not merge PR #258 because two PR check suites remain pending, matching the owner's explicit no-merge condition for any pending check. No merge SHA exists.
- **Deploy Worker:** No post-merge Deploy Worker run was expected or observed because PR #258 was not merged. No workflow was run, dispatched, or rerun.
- **Scope:** Read-only CI/PR inspection plus this CENTER note. No secrets, variables, gates, pins, destinations, or Rubika messages were touched.
- Branch protection status could not be read with the connected GitHub integration (HTTP 403); no required-check configuration was changed or inferred. The two pending suites are listed explicitly rather than assumed optional.

---

## 2026-12-01 — PR #258 final CI recheck

- Rechecked the existing automatic CI for `rubika-agent` PR #258 at head `6840e35623069f04581e911eef8f7351838fba40`; no workflow was manually dispatched or rerun.
- **All executed test workflows passed:** Cloud bootstrap checks #46677233339 — success; Agent brain checks #46677233197 — success; Console Playwright smoke #46677233249 — success. The Playwright job completed the Chromium installation and mocked browser suite successfully.
- **CodeQL passed:** Analyze (actions), Analyze (javascript-typescript), Analyze (python), and the GitHub Advanced Security CodeQL check suite — all success.
- **External checks remain pending:** Cloudflare Workers and Pages check suite — queued, zero check runs; DeepSource check suite — queued, zero check runs. They have not reported a success or failure.
- Therefore, every executed test/workflow is green, but not every GitHub check is complete. PR #258 remains open and unmerged.
- Scope unchanged: status-only inspection; no workflow dispatch/rerun, no Rubika message, no secrets/variables/gates/pins/destinations changes.

---

## 2026-12-01 — PR #258 test fixture replacement; Cloud bootstrap passed

- **Requested file-only replacement completed:** On `rubika-agent/feat/source-quiz-auto-publish`, replaced only `tests/test_source_quiz_publish.py` with the newly attached file exactly as supplied. The verified Git blob SHA is `0cf23b251dbe8d323ccafedc63a35b5358a92199`, matching the expected Git blob hash computed from the uploaded 5,969-byte UTF-8 file. No other file was edited in this commit.
- **Commit:** `6840e35623069f04581e911eef8f7351838fba40` — GitHub's commit file list contains exactly `tests/test_source_quiz_publish.py`.
- **PR #258:** [Add scheduled source quiz auto-publish](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/258) remains **open and not merged**. Current head: `6840e35623069f04581e911eef8f7351838fba40`.
- **CI results on this head at final inspection:**
  - [Cloud bootstrap checks #46677233339](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46677233339) — **success**. Unit tests, subtitle tools tests, libass artifact uploads, Mob X subtitle pipeline tests, audio decode tests, speech gate tests, Cloudflare Worker unit tests, and self-test all succeeded. The live Worker smoke and Rubika credential verification steps were skipped by the PR CI.
  - [Agent brain checks #46677233197](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46677233197) — **success**.
  - [Console Playwright smoke #46677233249](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46677233249) — **still in_progress** at final inspection; job remained on the `Install Chromium` step, with the mocked browser suite not yet started. No final conclusion available.
  - CodeQL: `Analyze (actions)`, `Analyze (javascript-typescript)`, and `Analyze (python)` — **success**; CodeQL check — **success**.
  - Cloudflare Workers and Pages and DeepSource check suites — **queued**, each with zero check runs and no conclusion at final inspection.
- **Failure detail request:** Cloud bootstrap did not fail, so there are no failing test names or error traceback lines to report for that workflow.
- **Operational boundary:** PR #258 was not merged. No workflow was manually dispatched or rerun; no secrets or variables were changed; no Rubika message was sent; no other `rubika-agent` file or branch was changed. CI ran only from the automatic PR trigger.

---

## 2026-12-01 — Source quiz auto-publish PR #258 opened; CI partially failed

- **Backup:** `rubika-agent/backup/pre-source-quiz-auto-2026-12-01` was created from `main` at `258b9328643bdc34f812b355ab396f1b7d52cd38`. The backup still points to that exact pre-change SHA; `rubika-agent/main` was not changed.
- **Feature branch:** `feat/source-quiz-auto-publish`, head `e5fec75335fc5d469d6f66aab5589dcd0b3c02af`.
- **Exact attachments added (no edits):**
  - `agent/source/quiz_publish.py` — blob SHA `a653a0bc509ae2a6b7118c2e43267170d53e6cb8`.
  - `tests/test_source_quiz_publish.py` — blob SHA `074034e17fba39bb36de6b87428c9973c4c6c061`.
  - `.github/workflows/source-quiz-publish.yml` — blob SHA `11a2803412921454f36a31a1a4cc422e16ff88ff`.
  All three Git blob SHAs were verified against the uploaded originals. The target paths did not exist on the original `main`.
- **PR #258:** [Add scheduled source quiz auto-publish](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/258) — base `main`, head `feat/source-quiz-auto-publish`; **open, not merged**. Head SHA: `e5fec75335fc5d469d6f66aab5589dcd0b3c02af`.
- **CI on the PR head:**
  - [Agent brain checks #46676340980](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46676340980) — **success**.
  - [Console Playwright smoke #46676341298](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46676341298) — **success**.
  - [Cloud bootstrap checks #46676341208](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46676341208) — **failure**. Its unit-test step ran 797 tests and reported one failure plus one error: the supplied `test_main_destination_must_not_be_test` and `test_test_mode_uses_test_channel_and_skips_ledger` fixtures use `c0TESTTESTTEST`, which does not match the repository's hash-pinned TEST channel identity. Consequently the MAIN validation test receives no `reason`, and the test-mode case returns `skipped` instead of `sent`. The subsequent subtitle-layout artifact upload also failed because its expected PNG files were absent.
  - CodeQL and its Actions, JavaScript/TypeScript, and Python analyses — **success**.
  - Cloudflare Workers and Pages and DeepSource check suites remained **queued** with zero check runs at the final inspection; no conclusion was reported for either.
- **Operational boundary:** no workflow was manually dispatched or rerun; the new scheduled publisher workflow was not run; no repository variable, secret, gate, pin, or destination was changed; no Rubika message was sent; no merge was performed. The PR's automatic CI checks were the only workflows observed running.
- **Next:** PR #258 remains open with a failing Cloud bootstrap check. Because the supplied files were required to remain byte-for-byte unchanged, no test fixture edits or retries were made.

---

## 2026-12-01 — PR #256 and #257 squash-merged; Worker deploy succeeded

- **PR #256 — Mob translation glossary + proper-name validator:** [squash-merged](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/256). Merge SHA: `ecc28556e4fd1fa7881ef179e5fdf868205321a8`.
- **PR #257 — owner recognition in group probes:** [squash-merged](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/257), after #256. Merge SHA: `c1c9de49fe220c38391601dd9104f5904eb24fcf`.
- **Final main SHA:** `c1c9de49fe220c38391601dd9104f5904eb24fcf`, matching the #257 merge SHA.
- **Automatic Deploy Worker:** [run #46630107661](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46630107661) — workflow `Deploy Cloudflare Worker`, event `push`, head SHA `c1c9de49fe220c38391601dd9104f5904eb24fcf`, conclusion **success**.
- This completes the requested order: #256 first, then #257; both were squash-merged after the owner-authorized review instruction and successful PR CI.
- Scope boundary: no secrets, variables, gates, migrations, pins, or destinations were changed. No manual workflow dispatch, Rubika message, D1 write, or publishing action was performed. The deployment was the automatic push-triggered run after #257.

---

## 2026-12-01 — Mob translation glossary and owner group GUID PRs opened

### PR #256 — Mob translation glossary + proper-name validator
- [PR #256](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/256) is open and **not merged**. Base: `main` at `0932a2ae313aee06bafc998208d678ce61a90416`; reviewed head: `a60bdfd26e6dd7e7a54fa6d10488563a718e24df`.
- Changes are limited to `agent/brain/mob_glossary.py` (new), `agent/brain/mob_translation.py`, and `tests/test_mob_glossary.py` (new). Glossary name validation is applied to translator_factory, Groq/OpenRouter results, and Worker-AI fallback. Three requested unit tests were added.
- Branches retained: `backup/pre-mob-glossary-validator-2026-12-01` and `feat/mob-glossary-validator-2026-12-01`.
- CI: **all 7 checks succeeded** on the PR head: [Agent brain checks #46626064186](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626064186), [Cloud bootstrap checks #46626064152](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626064152), [Console Playwright smoke #46626064151](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626064151), CodeQL [#142568318270](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/142568318270), and all three CodeQL analysis jobs.

### PR #257 — owner recognition in group probes
- [PR #257](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/257) is open and **not merged**. Base: `main` at `0932a2ae313aee06bafc998208d678ce61a90416`; reviewed head: `9c94651a25cfad330f27585f8a64adbd7f9264f2`.
- Changes are limited to `src/owner_panel.js` and `tests/worker.test.mjs`. An owner `u0` sender GUID is remembered only for a private event after owner-role verification. Group probe ownership checks the legacy owner ID or the saved sender GUID. The main channel hash label was corrected. No `owner_user_guid` value was added to `/debug`.
- Worker coverage verifies both a saved owner sender (true) and a different sender (false).
- Branches retained: `backup/pre-group-owner-user-guid-2026-12-01` and `feat/group-owner-user-guid-2026-12-01`.
- CI: all active checks succeeded, including [Cloud bootstrap checks #46626073931](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626073931), [Console Playwright smoke #46626073952](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626073952), [Agent brain checks #46626074022](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626074022), [read-only free X API probe #46626074001](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46626074001), CodeQL [#142568367442](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/142568367442), and all three CodeQL analysis jobs. The claim/stage, media-delete, and publish jobs were **skipped**.

### Scope and operational safety
- Both PRs remain open for owner review; neither was merged.
- No secrets, variables, gates, migrations, pins, or destinations were changed. No manual workflow dispatch, Rubika message, D1 write, or publishing action was performed.
- CI was triggered automatically by the pull requests. The opt-in live Cloudflare health and Rubika credential-check steps were skipped on these PR events.

---

## 2026-11-29 — Group probe, translation prompt, and TikTok owner-review recon

### PR A — group probe v2
- PR [#253](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/253) was already squash-merged on 2026-11-28.
- Reviewed head: `261f3ebc167471a432400191df7540915718efcf`; merge SHA: `4b9c2fd621c217d9d4957a759ebd60ffff629ea1`.
- Changed files were exactly `src/owner_panel.js` and `tests/worker.test.mjs`. The change adds sanitized, rate-limited group-event diagnostics and normalization coverage for sender/reply/file metadata.
- All four PR checks passed. The automatic Worker deploy run [#46189750592](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46189750592) also succeeded on the merge SHA.
- Retained branches: `backup/pre-group-probe-2026-11-28` and `feat/group-probe-2026-11-28`.

### PR B — better Persian translation prompt
- PR [#254](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/254) was already squash-merged on 2026-11-28.
- Reviewed head: `92c6c3e436ed533069066b32514f838424a5ef13`; merge SHA: `3190b3e52c56704584de27ed7838b9d3689cadf9`.
- The only changed file was `agent/brain/mob_translation.py`. The official-caption translation prompt was improved; the subtitle-specific branch and provider flow were left unchanged.
- All three PR checks passed.
- Retained branches: `backup/pre-translation-prompt-2026-11-28` and `feat/translation-prompt-2026-11-28`.

### STEP C — read-only owner-review recon
- Scope: three TikTok IDs `7676853601704201480`, `7649557800321846546`, and `7649506594060848391`. D1 inspection used SELECT-only queries; no rows were written.
- At the inspected D1 snapshot, all three `automation_queue` rows were still `status=failed`, `last_error_code=needs_owner_review`, and `owner_review.state=pending`, with reason `music_probability_ambiguous`. Their music probabilities were respectively `0.5418`, `0.4951`, and `0.4438`; each had `has_audio=true` and `has_music=null`. No `decided_at`, `owner_override`, or `owner_override_reason` fields were present. Matching `items` and `delivery_attempts` rows were absent.
- The three newest matched `daily-queue-processor` runs inspected were [#46184334816](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46184334816), [#46186727274](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46186727274), and [#46186991644](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46186991644); all completed successfully. Their inspected job logs did not contain these three IDs. Report artifacts were downloaded but their contents were not extracted/read, so no conclusion is recorded about their internal result arrays.
- Code-path review: `queue_worker.py` carries owner-review context into the candidate; `orchestrator.py` and `policy.py` require an approved review state, an explicit owner override, and an allowlisted reason. The override remains narrow and does not bypass the remaining source, keyword, audio, quality, and other publish checks. `console_tiktok.py` changes a valid approved row to `queued`, clears `needs_owner_review`, and records the approval metadata; the pending-review list selects only pending rows.
- Therefore, the confirmed explanation for these exact three IDs is that the inspected rows were **still pending, not approved**. The available three-run log sample does not establish why they may have appeared repeatedly; it cannot distinguish an approval that did not persist from a later recreated review event.
- Provider configuration observed in `ai_provider_clients.py`: Groq defaults to `openai/gpt-oss-20b`; OpenRouter defaults to `openrouter/free`. Official translation currently tries Groq first and OpenRouter second, with the existing Workers AI translation fallback. `GROQ_MODEL` and `OPENROUTER_MODEL` are provider-level settings, not role-specific. No provider settings were changed.
- No D1 writes, workflow dispatches, Rubika messages, publishing, secret/variable/gate/pin/destination changes, or changes to protected PRs/items were performed for this recon.

### Final status
- PRs #253 and #254 were already merged and were not recreated or merged again.
- MAIN remains locked under the existing project restrictions. This note records completed work and read-only findings only.

---

## 2026-11-25 — Source-AI provider decision corrected

- GitHub Models is **RETIRED (2026-07-30)** and is not an engine. Gemini free tier returned HTTP 403. Cerebras requires a payment card. The Source-AI engine order is **Groq first, OpenRouter second**. Workers AI remains limited to music detection and translation fallback.

---

## 2026-11-24 — Gemini API smoke test PR #236 merged; manual dispatch blocked

- **FACT — rubika-agent PR #236:** squash-merged with SHA `0de6320714861bff2b4f59a39048d0f2d5f9ed21`. The change adds the manual Gemini Flash smoke test, its three offline unit tests, and the workflow `Gemini API smoke test`.
- **FACT — CI:** all 7 PR check runs completed with `success` on reviewed head `d8ca7823c694acf602ad45135409cc7d4eb73616`. The backup branch `backup/pre-gemini-smoke-2026-11-24` remains at the pre-change main SHA `ca37bd25b05a2e5b084d5d1975ea1d2d9022cbce`.
- **Authorized manual run result: NOT DISPATCHED.** The browser automation tool rejected startup because its wallet balance was `-$0.20`; execution never began. No GitHub Actions run was created, no Gemini API request was sent, and therefore there is no run URL or final JSON line. No retry was made.
- **Free-tier note:** content sent on the Gemini free tier is used by Google to improve its products.
- **Next (proposals only; not implemented):** Gemini audio second opinion for music detection only when Workers AI confidence is below 0.70; possibly Gemini as the first translation provider. These are proposals, not production routing changes; existing Workers AI behavior remains unchanged until a separate owner-approved change.
- **Safety:** no secret value was read or printed; no secret, variable, gate, pin, destination, D1 state, Rubika message, or publishing action was changed or performed.

---

## 2026-11-24 — rubika-agent PR #234/#235 merged

- **PR #234** merged with squash SHA `0507cd8b11542272294b59ec4345674c4b0564a6`: Persian text commands mirror the owner-panel buttons: `/اسکن_و_انتشار /اسکن /بازبینی /توقف /ربات /تلاش_مجدد /وضعیت /صف /گزارش /خطاها /راهنما /منو`. These commands are listed in the help screen. `/fix` and `/تازه` clear stale panel state and send a fresh panel.
- **PR #235** merged with squash SHA `ca37bd25b05a2e5b084d5d1975ea1d2d9022cbce`: added `docs/SOURCE_AI_DESIGN_FA.md`. This is **phase 0 only**; phase 1 has not started. Owner decisions remain pending: output language, drafts per day, polls support, and caption style.
- **Pending:** send scan summary to PV; web-console power tab; a further authorized D1 re-queue of 13 failed TikTok music rows, only on the owner's explicit order. No re-queue is authorized or performed by this note.

---

## 2026-11-24 — owner-authorized one-time TikTok music-failure re-queue

- **FACT — D1 re-queue:** after the exact eligibility SELECT found **13** TikTok rows, the one owner-authorized UPDATE changed those 13 rows from `failed` to `queued`, cleared `last_error_code`, and set `updated_at`. `RETURNING` returned 13 IDs and D1 `meta.changes=13`. Cloudflare's `meta.rows_written=39` includes index writes, so it is not the same measure as the number of queue records changed.
- **Status counts before → after:** `queued 0→13`, `failed 17→4`, `sent 109→109`, `processing 0→0`, `uncertain 0→0`, `skipped 7→7`.
- **Expected next step:** the next scheduled or intake-triggered queue run will re-process these rows; expected destination in the workflow is owner review **«در انتظار تأیید شما»**. The queue processor was not dispatched as part of this task.
- **PV button clarification:** **«🔁 تلاش مجدد ناموفق‌ها»** only retries Mob X link jobs; it does **NOT** retry TikTok queue failures.
- **Safety boundary:** no manual workflow dispatch, workflow enable/disable, secret/variable/gate/pin/destination change, Rubika message, or publishing was performed.

---

## 2026-11-24 — rubika-agent PR #233/#232 merged; deep scan and no-music owner review

- **FACT — [rubika-agent PR #233](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/233):** squash-merged; merge SHA `9c717a6f5f6d498229a64101aa3715bcc98f69b5`. Automatic [Deploy Worker #45282506254](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/45282506254) completed with **success**. Normal/scheduled discovery examines the 8 latest videos of every selected page, including console-added pages; the source-created-at date cutoff is disabled. Owner button **«🚀 اسکن و انتشار»** requests a deep scan of up to 100 latest videos per page and up to 20 new queue items per press.
- **FACT — [rubika-agent PR #232](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/232):** squash-merged; merge SHA `d049e74b12cdf79668567adef0442c3f92a42cb6`. All PR checks succeeded. Automatic [Deploy Worker #45282695961](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/45282695961) completed with **success**. TikTok videos with an audio stream but no detected music enter **«در انتظار تأیید شما»** with reason `music_not_detected`; videos with no audio stream remain ineligible for publication.
- **FACT — [rubika-agent PR #227](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/227):** closed unmerged as a duplicate of [#230](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/230), which is merged. Its branch was kept.
- **Owner next steps:** press **«🔁 تلاش مجدد ناموفق‌ها»** once, then **«🚀 اسکن و انتشار»**.
- **Pending:** text commands and `/fix`; scan summary in PV; web-console power tab.
- **Finding:** 5 videos from `@sexter.aep` were rejected by `required_keyword_missing`; they did not match Poppy Playtime relevance.
- **Safety boundary:** no secrets, variables, gates, pins, destinations, or power state were changed; no workflow was manually dispatched or enabled/disabled; no Rubika message or publication occurred.

---

## 2026-11-23 — rubika-agent PR #230 merged; PV bot power switch

- **FACT — [rubika-agent PR #230](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/230):** squash-merged; merge SHA and verified `rubika-agent/main`: `31f055f6c8131bcfc8047dcf1ad8c680290bc93b`.
- Added the PV **⏻ خاموش/روشن کردن ربات** control. **OFF** sets `bot_off` and `publishing_paused`, disables the six scheduled workflows through the GitHub API, and makes Worker cron skip while `bot_off` is active; **ON** re-enables those workflows. This records feature behavior, not a change to the current power state.
- **FACT — [rubika-agent PR #231](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/231):** squash-merged; merge SHA `986af02d39518493a585d7ee67f82ba9c55e5ed`. The queue-success message no longer describes the queue as TEST-only.
- **Pending:** text commands and `/fix`; deep scan; audio-doubt routing to owner review (videos with no audio stream remain ineligible for publication even after owner approval); scan summary in PV; web-console power tab.
- **Safety boundary:** no secrets, variables, gates, pins, destinations, or power state were changed by this documentation task; no workflow was manually dispatched or enabled/disabled; no Rubika message or publishing occurred.

---

## 2026-11-23 — rubika-agent PR #229 merged; Termux cutoff flag survives `su -i`

- **FACT — [rubika-agent PR #229](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/229):** squash-merged; merge SHA and verified `rubika-agent/main`: `59e98e65f9be29d10b823f3f70d14cccf10f6376`.
- The `.github/workflows/termux-docker-discovery.yml` workflow now passes `TERMUX_IGNORE_SOURCE_CREATED_AT` to the Termux container through a read-only mounted flag file, then restores the variable after `su -i`. The previous environment-only handoff was lost during the privilege transition.
- **Expected next-run evidence:** the PV button **«🚀 اسکن و انتشار»** should now report `tiktok_source_cutoff_ignored=true` when its run requests that behavior. No workflow was manually dispatched to verify this.
- **Owner decision:** do not re-send the videos that were delivered only to TEST; the owner manually posted them to MAIN. No resend was attempted.
- **Pending diagnostic gap:** 11 TikTok queue rows remain `status=failed` with `last_error_code=music_probability_ambiguous`. They have no matching `items` rows or `delivery_attempts`; D1 therefore lacks the audio/probability diagnostics needed to determine why they did not enter owner review. This is a diagnostic follow-up, not authorization to retry or publish them.
- **Safety boundary:** no Secrets, Variables, gates, pins, or destinations changed; no workflow was manually dispatched; no Rubika messages or publishing occurred.

---

## 2026-11-22 — rubika-agent PR #226 merged; PV scan-and-publish button

- **FACT — [rubika-agent PR #226](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/226):** squash-merged; merge SHA: `e30c6eca467a843c71bd28f3fbea4a1d6fe6e7c7`.
- Added the owner-only PV button **«🚀 اسکن و انتشار»** (`p_scan_pub`). It is blocked closed while publishing is paused or the pause state cannot be verified.
- Confirmation dispatches normal Termux discovery now (`dry_run=false`); eligible videos enter the queue and the TikTok queue processor runs. The destination follows the TikTok gate (`open` = MAIN).
- The existing **«🔎 اسکن فوری — فقط گزارش»** action remains report-only (`dry_run=true`).
- **Next:** before implementing the Bot OFF switch, inventory every automatic trigger. The switch should stop discovery, intake, queue processing, cron, and publishing while keeping the owner panel available.
- **Safety boundary:** no secrets, variables, gates, pins, or destinations were changed; no workflow was manually dispatched; no Rubika message or publication was performed.

---

## 2026-11-21 — rubika-agent PR #224 merged; owner-approved Mob X link MAIN route

- **FACT — rubika-agent [PR #224](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/224):** squash-merged; merge SHA and verified `rubika-agent/main`: `e4978b66f7d257314421c87f9c5504d1bf7a7aad`.
- The owner-approved Mob X link now publishes to MAIN when `RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE` is exactly `open` (TEST otherwise). The owner-link jobs in both `.github/workflows/mob-x-link-processor.yml` and `.github/workflows/mob-x-news-production.yml` route the effective `RUBIKA_CHANNEL_GUID` from `RUBIKA_MAIN_CHANNEL_GUID` only under that exact condition; `agent/brain/mob_x_link_publisher.py` uses `assert_test_channel_destination`.
- Every real-content path now has a MAIN route (TikTok queue, Mob auto news, Mob owner link). Test tooling stays TEST by design.
- **Remaining cosmetic text:** owner-panel strings still say “test channel” (`src/owner_panel.js` around lines 919 and 1197–1245) and the uncertain-delivery notice in `agent/brain/mob_x_link_publisher.py`.
- **Gate status:** gate values were not independently verified; this records routing behavior only, not a live gate state.

---
## 2026-11-21 — rubika-agent PR #223 merged; TikTok queue routing updated

- **FACT — [rubika-agent PR #223](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/223):** squash-merged after all 7 checks succeeded on reviewed head `be589905c33d97d7fe5babfeedc3edf3d3b26aac`; merge commit and verified `rubika-agent/main` SHA: `10893f7b168c15e6f6567c3d80a7ffff6245b2ab`.
- **FACT — workflow behavior on main:** `.github/workflows/daily-queue-processor.yml` now routes to MAIN whenever `RUBIKA_AGENT_TIKTOK_EDIT_QUEUE_PRODUCTION_GATE` is exactly `open`, including scheduled runs and `workflow_dispatch` runs (the chained Termux/queue-intake paths and owner-panel runs), unless `force_test_channel=true`. The optional boolean input defaults to `false`; setting it to `true` keeps that run on TEST for testing a new feature.
- **Owner principle:** TEST is only for testing new features; everything already tested goes to MAIN.
- **Gate status:** Secret/Variable values were not read back; whether the gate is currently open is **not independently verified**. This entry records the merged routing behavior, not live gate state.
- **Next:** confirm the first real MAIN delivery by verifying owner receipt and no duplicate messages. Cosmetic follow-up: the owner notification text still says TEST-only.
- **Safety boundary:** no Secret, Variable, gate, pin, or destination was changed; no workflow was dispatched; no Rubika message or publication was performed.

---

## 2026-11-21 — rubika-agent PR #222 merged; owner approves both MAIN routes

- **FACT — rubika-agent [PR #222](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/222):** merged; squash merge SHA: `dcc8a161c0b700bb10f87a6f4016f8eaf3bd5f69`. The merged `agent/brain/rubika_publisher.py` defines both `RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE` and `RUBIKA_AGENT_TIKTOK_EDIT_QUEUE_PRODUCTION_GATE` in `_MAIN_GATE_ENV_NAMES`.
- **Owner approval (2026-11-21):** the owner has provided written approval for `RUBIKA_AGENT_TIKTOK_EDIT_QUEUE_PRODUCTION_GATE` and reports that he opened it himself. Together with the earlier written Mob X approval recorded below, both the Mob X news and TikTok edit-queue MAIN routes are owner-approved.
- **Owner-declared operational status:** “MAIN publishing is live from both paths.” This records the owner's declaration and the merged route-specific implementation; it is **not** an independent verification of GitHub Variable values. The current values of either route gate were not read back or verified in this review.
- **Destination behavior found in the current workflows:** both `.github/workflows/mob-x-news-production.yml` and `.github/workflows/daily-queue-processor.yml` switch the effective `RUBIKA_CHANNEL_GUID` from the shared TEST Secret to the separate `RUBIKA_MAIN_CHANNEL_GUID` only for `schedule` events when their respective route gate is exactly `open` and the MAIN credential is present and differs from the TEST pin. `workflow_dispatch` leaves the effective destination on TEST. The Termux discovery workflow currently chains the daily queue processor using `workflow_dispatch`, so that chained queue path remains TEST. A missing/closed gate also leaves TEST selected rather than stopping the whole workflow.
- **Recent run evidence (2026-11-21):** Mob scheduled run [#219](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44929518429) emitted `mob_x_main_destination_gate_open=true`, but found no eligible posts and reported `nothing_new` / 0 published. Mob dispatch runs [#220](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44930401810) and [#218](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44904227883) emitted `false`. The latest TikTok queue runs [#886](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44936162200), [#885](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44933377784), and [#884](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44930646209) were all `workflow_dispatch`, emitted `tiktok_production_destination_gate_open=false`, and ended `queue_empty` with 0 sent and 0 failed. These runs do not prove that either gate is currently open or that MAIN publication has occurred.
- **Safety boundary for this record:** no Secret or Variable value, token, or channel GUID was read or changed; no gate, pin, or destination was changed; no workflow was dispatched; no Rubika message or publication was performed. Historical entries below are retained as historical snapshots; this entry supersedes their earlier “TikTok remains TEST-only / approval not given” status.

---

# CURRENT — وضعیت فعلی پروژه / Current Project Snapshot

## 2026-11-21 — owner approval #2 recorded: Mob X news MAIN gate only

- **FACT — written owner approval (2026-11-21), exact text:** «تأیید می‌کنم gate خبر Mob، یعنی RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE، را open کنم.»
- **Scope:** this approval applies only to `RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE`. The owner will set the repository Variable himself, with the exact value `open`. This PR only records the approval: it does not change or verify the Variable. Until independently verified after the owner's action, report this gate as **not verified open** (fail-closed).
- **TikTok remains CLOSED:** approval #1 for `RUBIKA_AGENT_TIKTOK_EDIT_QUEUE_PRODUCTION_GATE` has not been given. The TikTok sender remains TEST-only and requires its own destination-aware sender PR before it can target MAIN.
- **Rollback:** clear/unset `RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE`; an empty/missing value is fail-closed.
- **Checklist-order deviation — owner decision:** Mob approval #2 was given before TikTok approval #1, contrary to the checklist sequence. The owner chose this order because the TikTok sender cannot publish to MAIN yet. This is not TikTok approval and does not authorize any other MAIN publishing path.
- **Operational boundary:** MAIN is not globally unlocked. This record is limited to the Mob X news gate and does not claim that the gate is currently open.

---

## 2026-11-21 — rubika-agent PR #221 merged; Mob sender is destination-aware

- **FACT — rubika-agent [PR #221](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/221):** squash-merged; merge SHA: `856194e464404ee018b1dc7bdc2174aca1a9b27e`.
- **FACT — Mob X news sender:** destination-aware for the Mob X news path. MAIN is allowed only when `RUBIKA_AGENT_MOB_X_NEWS_MAIN_CHANNEL_GATE=open`, the separate `RUBIKA_MAIN_CHANNEL_GUID` matches the exact destination, and that MAIN secret is not the TEST pin. The default gate state remains closed.
- **FACT — TikTok edit-queue sender:** remains TEST-only for MAIN. It needs its own destination-aware sender PR and its own gate: `RUBIKA_AGENT_TIKTOK_EDIT_QUEUE_PRODUCTION_GATE`.
- MAIN remains **LOCKED**. Owner approval #2 (Mob-only) was recorded on 2026-11-21; approval #1 (TikTok) has not been given. This documentation does not mean the Mob gate variable has been opened; see the approval record below.

---

## 2026-11-21 — Mob MAIN gate merged; sender remains TEST-only

- **FACT — rubika-agent PR #220:** squash-merged; merge SHA: `66a655f0f36045ee434a3853029349a611c02e8c`.
- **FACT — rubika-agent PR #215:** closed unmerged after posting the supersession note; its branch was kept.
- MAIN remains **LOCKED**. The sender-side TEST-pin guards (`rubika_publisher.assert_test_channel_destination`, `mob_x_rubika.send_test_channel_once`, `mob_x_link_publisher.publish_one`, and E2E senders) remain TEST-only. Therefore Mob cannot publish to MAIN even with its new workflow gate open.
- **Next:** design a destination-aware sender PR; Claude to design this next step. No sender behavior is changed by this housekeeping update.

---
## 2026-11-21 — Mob MAIN gate split; MAIN credential issue resolved

- **FACT — rubika-agent PR #220:** [new Mob-gate-only PR](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/220) supersedes stale PR #215. Head SHA: `bf0c7849ef30a8f76c44615f9fafe64d20b6ab7f`; scope is only the Mob X MAIN-gate code/workflow/tests and Persian evidence checklist. PR #215 remains open and untouched; close #215 only after review of #220. Parity inventory pending review. MAIN remains **LOCKED**.
- **FACT — `main_chat_failed` SOLVED 2026-11-19:** the web `#c=` ID was not the Bot API `chat_id`; secret `RUBIKA_MAIN_CHANNEL_GUID` was replaced with the ID observed in a real channel event. Read-only preflight run #21: `ok=true`, `failure_stage=none`, `main_destination_accessible=true` via `get_chat`, `main_guid_sha256_prefix=b7602acb9423`; no message sent. The raw channel ID is intentionally not recorded.

---
## 2026-11-19 — PR #219 merged; channel-event diagnostic

- **FACT — [rubika-agent PR #219](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/219):** squash-merged after all 10 checks concluded `success` or `skipped`. Reviewed head SHA: `04287523b5f78deac4bd8159cc6226a5f2fe6d05`; merge SHA and current `rubika-agent/main`: `d06f2be7005945724e2ab258fd54b2d25bc08d84`.
- **FACT — automatic Deploy Worker:** [run #44520156969](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44520156969) completed with conclusion `success` on the merge SHA. No manual workflow dispatch was used.

channel-event diagnostic merged (owner_panel.js, state key last_channel_event, shown in /debug). Owner will post one message in TEST then one in MAIN, then run /debug in the bot PV and send the last_channel_event line. MAIN still LOCKED; #215 unreviewed/unmerged.

---
## channel read-only probe result 2026-11-19

Run: [#44517168756](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44517168756) — workflow and `probe` job conclusion: `success`.

Top-level:
- `bot_identity_ok`: `true`
- `bot_error_type`: absent from final JSON

| Field | TEST (`label=test`) | MAIN (`label=main`) |
|---|---:|---:|
| `guid_present` | `true` | `true` |
| `guid_len` | `32` | `32` |
| `guid_first2` | `c0` | `c0` |
| `guid_sha256_prefix` | `0c939688dd55` | `83dc2fe315b4` |
| `pin_match` | `true` | `false` |
| `ok` | `true` | `false` |
| `status` | `OK` | `INVALID_INPUT` |
| `description` | `null` | `null` |
| `dev_message` | `null` | `null` |
| `response_keys` | `["data","status"]` | `["status"]` |
| `exception_type` | `null` | `null` |
| `chat_type` | `Channel` | `null` |
| `echoed_id_matches` | `true` | `null` |

MAIN still LOCKED; #215 unreviewed/unmerged.

## 2026-11-19 — PR #218 merged; manual read-only channel probe awaiting owner run

- **FACT — [rubika-agent PR #218](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/218):** squash-merged after all 7 CI checks succeeded on head `f7e2ecdad83e197b708f0b23e50043defab112a0`. Merge SHA and current `rubika-agent/main`: `fe31aa089e33215790ab658f65f64777ad8553ca`.
- **Backup retained:** `backup/pre-channel-read-probe-2026-11-19`.
- **Owner action:** the owner manually ran [Rubika channel read-only probe #44517168756](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44517168756) on `main`; the run and `probe` job completed successfully. The sanitized JSON result is recorded below.

channel read-only probe merged (workflow 'Rubika channel read-only probe', manual); owner-run #44517168756 completed successfully; JSON recorded below. MAIN still LOCKED; #215 unreviewed/unmerged.

## 2026-11-19 — PR #217 merged; read-only MAIN preflight result

- **FACT — PR #217:** [Improve read-only MAIN preflight diagnostics](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/217) was squash-merged. Reviewed head SHA: `2fbf8aafbe0da306955a57989c4524b37f8d9410`; merge SHA: `1beb6003b7e83152ed1dd25dba225f6200c36b4a`.
- **FACT — automatic preflight:** the existing push-triggered [Rubika main-channel credential preflight run #44511714512](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/44511714512) started on the merge SHA and completed with failure. No manual workflow dispatch was used.
- **FACT — final JSON line from the run log:** `ok=false`, `failure_stage=main_chat_failed`, `bot_identity_ok=true`, `main_matches_test_pin=false`, `main_destination_accessible=false`, `accessible_via=null`, `chat_exception_type=null`, `chat_response_status=INVALID_INPUT`, `chat_response_description=null`; `read_only_checks` contains only `get_chat` with `ok=false` and `status=INVALID_INPUT`; `read_only_method_presence` reports `get_chat=true` and all other allowlisted methods false. Exact sanitized JSON:
```json
{"ok":false,"failure_stage":"main_chat_failed","bot_identity_ok":true,"main_matches_test_pin":false,"main_destination_accessible":false,"accessible_via":null,"chat_exception_type":null,"chat_response_status":"INVALID_INPUT","chat_response_description":null,"read_only_checks":[{"method":"get_chat","ok":false,"status":"INVALID_INPUT"}],"read_only_method_presence":{"get_admin_chats":false,"get_channel_info":false,"get_chat":true,"get_chat_admins":false,"get_chat_info":false,"get_chat_member":false,"get_chats":false}}
```
- **FACT — separate pull-request checks:** all required PR checks passed on reviewed head `2fbf8aafbe0da306955a57989c4524b37f8d9410`; the actual MAIN verification job was skipped for the PR and only ran after merge via the existing push trigger.
- **Operational lock:** main channel still LOCKED; #215 still unreviewed and unmerged. No cause is inferred for `main_chat_failed`.
- **Backup retained:** `backup/pre-main-channel-preflight-diag-2026-11-19`.
main_chat_failed: get_chat returned INVALID_INPUT with empty description; cause not yet determined; MAIN still LOCKED; #215 unreviewed/unmerged.

**Date:** 2026-11-19  
**Project:** Rubika-Agent  
**Canonical repo:** `hosseinasgari898989-dev/rubika-agent`

## وضعیت / Status

- `rubika-agent/main`: `d06f2be7005945724e2ab258fd54b2d25bc08d84`
- `CENTER/main` before this docs-only follow-up: `b453b2c1e1565f66fa26c9cf7d522c58d26e5989`
- Runtime policy: TEST-only. MAIN channel remains **LOCKED**; no Go-Live approval was given.

## 2026-11-16 — PR #205/#206 merged؛ Task J preflight BLOCKED

- **FACT — Task H / [PR #205](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/205):** squash-merged. Exact reviewed head `33a4b3ebd3ef1ad70e2ea82373197755ba05189b`; all 3 checks passed on that SHA: Agent [43832466064](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43832466064), Cloud [43832466035](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43832466035), Playwright [43832466055](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43832466055). Merge SHA: `e062043dc159e4bfda1945856d038809bd33fe7f`.
- **FACT — Task I / [PR #206](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/206):** after #205 moved main, backed up the old head and synced the branch by a non-force merge commit `90f33f5362c3699ea971778d8315380efaac090a`. The overlapping `tests/worker.test.mjs` retained both H's owner/viewer access assertions and I's scan-now tests. All required checks passed on the updated head: Agent [43834195558](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834195558), Cloud [43834195596](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834195596), Playwright [43834195426](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834195426); Mob X workflow run [43834195466](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834195466) completed, with claim/stage, deletion and publish jobs skipped. PR squash-merge SHA and current `rubika-agent/main`: `44224aaa74e3915df1655db5e37bc81ac8397c7a`.
- **FACT — post-merge:** Deploy Worker [43834500279](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834500279), Pages [43834499628](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834499628), and deployed Worker health smoke [43834500250](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43834500250) succeeded on `44224aaa`. Read-only GET `/api/health` returned `ok=true`, `database=connected`, `mode=bootstrap`, `publishing=false`.
- **FACT — Termux cron dispatch path:** `src/workflow_cron.js` passes `null` for `termux-docker-discovery.yml`; `src/owner_panel.js:dispatchMobXWorkflow` maps that cron path to `inputs: { dry_run: "false" }`. The task-I tests verify that exact payload. The owner-facing Scan Now path remains explicitly `dry_run="true"`; it was not activated by this task.
- **FACT — first post-deploy Worker-Cron Termux run:** run [43835875253](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43835875253) started `2026-11-16T09:00:14Z` on main SHA `44224aaa`, 14 seconds after the configured 09:00 UTC Worker-Cron tick. GitHub labels it `workflow_dispatch` because the Worker calls the Actions dispatch API; the paired Mob X link-processor dispatch [43835886124](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43835886124) followed at `09:00:19Z`. The Termux job Summary explicitly rendered `Mode: normal metadata intake`, and `Persistent D1 intake: success`. It evaluated 41 candidates: 34 eligible, 7 filtered, 0 newly inserted, and 34 already existing. The deployed cron path is confirmed normal, not dry-run. No dry-run occurred between the final Worker deployment and this first cron-dispatched run.

- **FACT — downstream TEST queue run:** the Termux workflow confirmed `queue_processor_dispatch_http=204` and chained one TEST-only Daily queue processor [43836287929](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43836287929). Its result was `queue_empty`, `sent_count=0`, `failed_count=0`, `queued_remaining=0`; its storage cleanup reported `mode=apply` and `deleted_count=0`.
- **FACT — paired Mob X processor:** [run 43835886124](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43835886124) reported `publishing_attempted=false`, reason `no_owner_approved_mob_x_job`; Mob X media cleanup reported `deleted_count=0` and `d1_writes=0`. No Mob X post or media deletion occurred in that run.

- **FACT — Task J / read-only GO-LIVE preflight:** **BLOCKED**. The owner has not given explicit plain-text Go-Live approval; destination/admin verification and the complete TEST-channel end-to-end/capacity-alert checks are not evidenced by this preflight. Deployment and health checks passed, but they do not satisfy those missing gates. MAIN channel remains **LOCKED**; runtime stays TEST-only. No secret, variable, gate, migration, cron, quiet-hours, D1, Mega, publishing or channel state was changed.
- **Backup / docs branch for Task K:** `backup/pre-task-k-center-update-2026-11-16` / `docs/task-k-current-go-live-2026-11-16`. This entry is documentation only.

## 2026-11-14 — H2 final: PR #189 سپس #190 ادغام شدند

- [PR #189](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/189) با Squash ادغام شد؛ Head بررسی‌شده `ed3c20b6af8d5a8e101f0abe61b8b378edf364c6` و Merge SHA برابر `0f99d411ec92f99236b6d12cadeaab8e64eb8ff0` بود. هر سه Check روی همان Head موفق شدند.
- [PR #190](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/190) پس از sync ایمن با merge commit `cbeda2a370d2b8f6a3b4c99dd26853b96e9aa588` (بدون force-push) بررسی شد؛ هر سه Check روی Head نهایی `cbeda2a370d2b8f6a3b4c99dd26853b96e9aa588` موفق شدند و سپس PR با Squash در `27ccc5adf24e0ab69fefe8fb91eb5b18ae2b11d4` ادغام شد.
- Run [Worker health smoke #43544386078](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43544386078) روی SHA نهایی موفق شد؛ GET `/health` سلامت Worker و اتصال D1 را تأیید کرد.
- [GitHub Pages build/deployment #43544384971](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43544384971) روی همان SHA نهایی موفق شد.
- وضعیت عملیاتی همچنان TEST-only است و MAIN channel **LOCKED** باقی می‌ماند. هیچ Workflow دستی، D1 write، Mega عملیات، migration، secret/variable/gate/cron یا تغییر publishing انجام نشد؛ تست Health نیز AI، دانلود رسانه و Rubika post انجام نداد.

## ادغام‌شده / Merged — requested order

- [#186 — YouTube parking](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/186): reviewed head after main sync `83f1813158a83a3415db6729088e2eb438c81b0d`; merge/main SHA `c313f63e644393bcb084211828f235ff3bf9785e`. All 3 checks green: [Agent](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522216168), [Cloud](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522216157), [Playwright](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522216161). No park workflow dispatch or execution.
- [#187 — unique Mob X media + conservative cleanup](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/187): reviewed head after main sync `fffd58fb0280369c47256af2a0910917cf3bb39c`; merge SHA `200b9869fa93df546ada4b6dfbacff29a7263fa8`. All 4 checks green: [Mob X](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522820186), [Agent](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522820257), [Cloud](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522820294), [Playwright](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43522820256). Uncertain/recoverable references and legacy shared filenames are retained; no Mega deletion was run.
- [#185 — panel speed phase 2](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/185): reviewed head after main sync `f1ce5107d3c98267bb57566b58a719a71ca4b262`; final main/merge SHA `cd26f2c125f03f82c3adf96503f001bfc407e11f`. All 4 checks green: [Cloud](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523371121), [Agent](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523371125), [Mob X](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523371283), [Playwright](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523371128). D1 click queries `p_report/p_ai/p_status`: `43/37/32 → 14/13/13`.

Previous completed merges: #183 `cca06d974211538583597a7ad8abc0be17737a37`; #184 `dc03d0b3d0cfb981f2b5091076b3f0cd1f8ecc43`.

## پس از merge / Post-merge verification

- [Deploy Cloudflare Worker](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523625012): **success** on `cd26f2c`.
- [GitHub Pages build/deployment](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523624510): **success** on `cd26f2c`.
- [Deployed Worker health smoke](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523625033): **success**.
- [Console Playwright](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523625024) and [Cloud bootstrap](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43523625029) on final main: **success**.
- Read-only `GET /api/health`: `ok=true`, `service=rubika-agent`, `database=connected`, `mode=bootstrap`, `publishing=false`, `workflow_cron=null`. No health endpoint write/action was performed.
- Later automatic report commit: `github-actions[bot]` advanced main from `cd26f2c` to `5fc297c`, changing only `artifacts/termux_discovery.json`; it did not change Worker source. Pages on this artifact-only head succeeded: [43524150051](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43524150051). The latest Worker deployment remains the successful code-merge deployment above.
- Independent automation observed: Daily Rubika queue processor [run #477](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43524158398), actor `github-actions[bot]`, event `workflow_dispatch`, workflow conclusion **success**. Its queue report was operationally partial: `failed_count=0`, `sent_count=0`, `skipped_count=30`, `queued_remaining=30`. Its automatic storage-cleanup step ran in `apply` mode and reported exactly one deleted path: `/Rubika-Agent/staging/tiktok_7707409580694768948.mp4`. The cleanup report retained explicit protection for item `7694421166508838165`. This independent run was not started or cancelled by this task and is not the YouTube parking workflow.

## قفل‌ها / Locked

- MAIN channel and all routes to it remain **LOCKED** under GO-LIVE.md.
- Protected item `7694421166508838165` and `staging/tiktok-7694421166508838165-square1080x1080.mp4`: untouched; no read/move/delete/retry/resend.
- PRs [#166](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/166), [#17](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/17), and [#23](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/23): untouched.
- No manual workflow dispatch, D1 write, Mega deletion, migration, secret/variable/gate/cron/`quiet_hours` change, or main-channel action was initiated by this task. The YouTube parking workflow remains unrun. An independent bot-triggered Daily queue run is noted below.

## Owner-approved YouTube IDs

Owner approval covers only these exact 30 IDs; it does **not** mean the park operation has been run:

`youtube:agamsFTZh6s`, `youtube:0MD7Nk2WyaI`, `youtube:WrfEe3QY_YU`, `youtube:XttN2HoNXa8`, `youtube:jlEAp1HK5o4`, `youtube:kRH-RoP5stk`, `youtube:DM5MIUwcBGo`, `youtube:GvnZKPIjfSk`, `youtube:WB0lrwUYVt0`, `youtube:flIbd1yobH4`  
`youtube:vgEXCkjClnw`, `youtube:5VcR0MBISiY`, `youtube:DmTbveAWV2k`, `youtube:IQfGNIBExOY`, `youtube:JzbtA0ken-Y`, `youtube:clFsKUSEKmQ`, `youtube:5Wy0Mftm-js`, `youtube:8cR5Z0x4nwg`, `youtube:b-t0t5NSxFo`, `youtube:g6Ss6MN6eBs`  
`youtube:yfEPN8jWLDE`, `youtube:Xiaeg-BSZe8`, `youtube:iSf2GI1Sd-Q`, `youtube:sZ6SvR9OxK0`, `youtube:zSUIhgve6gY`, `youtube:0Ml2dBsP2Xk`, `youtube:EmlbH0Rom8U`, `youtube:IN0Wb7u43mQ`, `youtube:fyzLV_lL2aM`, `youtube:SOjI2Tg8yfA`

## OWNER TO-DOS

1. In Actions → **Park owner-approved YouTube queue rows**, run first with `dry_run=true` and verify exactly 30 matched; then manually run with `dry_run=false` and `confirm=true`. This workflow has not been dispatched or executed by this task.
2. In the TEST bot, press the panel **status**, **report**, and **AI** buttons; compare the displayed numbers and response speed.
3. Manually delete legacy Mega files `official/mob_x_media.jpg` and `official/mob_x_media.mp4` only after #187 is merged and after confirming no Mob X job is running. Neither file was listed or deleted by this task.

**Archive:** historical details stay in `STATE.md`. New chats read this file first.

## 2026-11-14 — PR #191 و #192 ادغام و بررسی پس از انتشار

- [PR #191](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/191) ابتدا با squash ادغام شد: head نهایی پس از sync با main برابر `111139671b6210a8c39e80f2d270984e83a48a13` و merge/main SHA برابر `ab70bbfafa0403ce7cb51c3c730a4b991e710791` بود. همهٔ checkها روی همان head موفق شدند.
- [PR #192](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/192) پس از sync با main شامل #191، با squash ادغام شد: head نهایی `e8da4a07bc6bb0d70a292992fd9fe2177652703c` و merge/main SHA برابر `7a09233a7dbc56f071b20a5cc9615ca67dccbb5f` بود. همهٔ checkها روی همان head موفق شدند.
- [Deploy Cloudflare Worker #43578001533](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43578001533) روی SHA نهایی موفق شد؛ [GitHub Pages build/deploy #43578001189](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/43578001189) نیز موفق شد.
- فقط GET خواندنی `/api/health` انجام شد: `ok=true`, `database=connected`, `mode=bootstrap`, `publishing=false`, `workflow_cron=null` (timestamp پاسخ: `2026-11-14T08:55:44.214Z`).
- TEST-only حفظ شد و MAIN همچنان **LOCKED** است. این کار هیچ D1 write، workflow dispatch، Mega deletion، migration، secret/variable/cron/gate یا تغییر publishing انجام نداد؛ آیتم محافظت‌شدهٔ `7694421166508838165` دست‌نخورده ماند.

---

## 2026-11-26 — Source drafts phase 1 merged

source drafts phase 1 merged (f1b10021aa86db2950d4335bca13428513194f30): agent/source (wiki reader, template quiz builder), manual workflow 'Source drafts' (dry run by default; send_to_pv sends drafts only to the owner's PV; nothing is published to a channel). Next: PV approve/reject buttons, ai_drafts ledger in D1, separate MAIN gate, polls via sendPoll (to verify), images only with verified licence.

## 2026-11-27 — Source drafts PV delivery and Mob X dispatch routing

source drafts now send one private message per draft (fe94d323ed1b82979f0cb246c1853ab54ac979ab); Mob X news now goes to MAIN whenever the Mob gate is exactly open, also for Worker-cron dispatches; force_test_channel=true sends a run to TEST (576ce536cd9b049c5b68ac264991eb825b72fed3).

---

## 2026-12-01 — Source quiz Persian explanation PR #259 opened; CI result recorded

- **Branch baseline:** rubika-agent/feat/source-quiz-explanation-fa was confirmed identical to main at 6afb1cc43407272733a89a9946a7413f455ce552 before changes.
- **Exact attachments committed:** The three uploaded files were written without edits or reformatting. Git blob IDs match the uploaded originals:
  - agent/source/quiz_templates.py — 6ad78d3c4376d96903f9e4ae81665c477b1ce363
  - agent/source/quiz_publish.py — a18d810764a29854bcc7432349cd2a1b68629493
  - tests/test_source_quiz_publish.py — 42e8dada924c9b16fba6a550bad1d4590456779a
- **Commits on the feature branch:** c0345905d3d1850f9b1db83f3138b719a1c908bb, da665140a9345a1e9fa5767663ea3b1949aacc3d, and final head d0397afa0923fc59131cd69dbe4b7dda396ddddc.
- **Changed paths verified against main:** exactly agent/source/quiz_publish.py, agent/source/quiz_templates.py, and tests/test_source_quiz_publish.py; no other paths changed.
- **PR #259:** [Source quiz: Persian explanation, chapter/species glossary, age-based ledger prune](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/259), base main, head feat/source-quiz-explanation-fa, head SHA d0397afa0923fc59131cd69dbe4b7dda396ddddc; state **open, not merged**.
- **Automatic PR CI on this head (no manual workflow dispatch/rerun):**
  - Agent brain checks [#46736942757](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46736942757) — **success**.
  - Console Playwright smoke [#46736942669](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46736942669) — **success**.
  - CodeQL, Analyze (actions), Analyze (javascript-typescript), Analyze (python) — **success**.
  - Cloud bootstrap checks [#46736942614](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46736942614) — **failure**. Unit tests ran 803 tests and reported one failure and one skip. The failing unchanged test is tests/test_source_quiz_norm.py::QuizNormTests::test_explanation_has_source_and_is_short: it expected https://example.test/x, but the returned text was ویکی Poppy Playtime · CC BY-SA. The subsequent subtitle-layout-matrix artifact upload also failed because /home/runner/work/_temp/subtitle-layout-matrix/*.png did not exist.
  - External check suites Cloudflare Workers and Pages and DeepSource remained **queued**, each with zero check runs and no conclusion at the latest inspection.
- **Scope boundary:** PR not merged. No workflows were manually run, dispatched, or rerun. No secrets, variables, gates, pins, or destinations were changed. No Rubika message or publishing action occurred.

---

## 2026-12-01 — PR #259 source quiz norm test replacement; CI rechecked

- **Requested attachment replacement:** On rubika-agent/feat/source-quiz-explanation-fa, replaced only tests/test_source_quiz_norm.py with the attached UTF-8 file, without edits or reformatting. The uploaded file was 1,419 bytes; expected Git blob SHA 0ca0489b71466b6d376bca093f03a3134ba4fd54 exactly matches the committed Git blob.
- **Commit:** 339014fe3ff186ab93a142d10e1ee903872cebab. GitHub's commit file list contains exactly tests/test_source_quiz_norm.py.
- **PR #259:** [Source quiz: Persian explanation, chapter/species glossary, age-based ledger prune](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/259) remains **open and not merged**. Head branch feat/source-quiz-explanation-fa; current head SHA 339014fe3ff186ab93a142d10e1ee903872cebab.
- **PR changed paths after this commit:** exactly agent/source/quiz_publish.py, agent/source/quiz_templates.py, tests/test_source_quiz_norm.py, and tests/test_source_quiz_publish.py.
- **Automatic CI on final head (no manual workflow dispatch or rerun):** all 7 Check Runs completed with **success**:
  - Cloud bootstrap checks [#46737862359](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46737862359) — success; unit tests and subtitle tools tests passed, then remaining worker/unit steps completed successfully.
  - Agent brain checks [#46737862414](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46737862414) — success.
  - Console Playwright smoke [#46737862475](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46737862475) — success.
  - CodeQL [#142966858030](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/142966858030) — success.
  - Analyze (actions), Analyze (javascript-typescript), Analyze (python) — all success in workflow run [#46737849663](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/46737849663).
  - No failing test or error was reported on this head.
- **External check suites still pending:** Cloudflare Workers and Pages — queued, zero check runs; DeepSource — queued, zero check runs. They have no conclusion; they are not reported as passed.
- **Scope boundary:** PR not merged. No workflows were manually run, dispatched, or rerun. No secrets, variables, gates, pins, or destinations were changed. No Rubika message or publishing action occurred.
2026-12-09 — report delivered to owner


## 2026-12-09 — Song diagnostics PR #306 stopped on unit-test failure

- **Base / branch / commit:** Read this file first. The current `rubika-agent/main` head was `f1cd250336032c039e289714cc1048996fd6c153`. Created `feat/song-diag` from that exact SHA. Commit: `c4e4f319f79007e8f0ff10076801cecf09ea5409` (`feat(song): add safe downloader diagnostics`).
- **Exact scope verification:** All six OLD text anchors across the requested YAML/Python replacements were present exactly once before editing. The commit changes exactly two files: `.github/workflows/song-download.yml` and `agent/source/song_finder.py` (31 additions, 1 deletion). The commit diff was re-read; no other path changed.
- **PR:** [#306 — feat(song): add safe downloader diagnostics](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/306), base `main`, head `c4e4f319f79007e8f0ff10076801cecf09ea5409`; **open, not merged**.
- **Seven core checks on that exact head (latest observed state):**
  - `brain-tests` — **success** (1 annotation); [run #48254930379](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48254930379).
  - `checks` — **failure**; [run #48254930447](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48254930447).
  - `console-browser-smoke` — **pending / in_progress**; [run #48254930439](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48254930439).
  - `CodeQL` — initially **neutral** because default setup could not find `/language:python`; subsequent completed result is **success**, title `No new alerts in code changed by this pull request`, 0 annotations; [check #148134438477](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148134438477).
  - `Analyze (actions)` — **success**.
  - `Analyze (javascript-typescript)` — **success**.
  - `Analyze (python)` — **success**.
- **DeepSource:** Check Suite remained **queued**, with 0 check runs and no conclusion at the latest read. No DeepSource alert was present in the available check data; this is **not** counted as passed. Cloudflare Workers and Pages also remained queued, 0 check runs.
- **Exact unit-test failure:** `checks` completed the unit-test step with one failure. The failing test is `test_song_finder.TestRobustness.test_no_secret_or_url_in_output`, at `tests/test_song_finder.py:359`. Exact traceback/output:
  ```
  FAIL: test_no_secret_or_url_in_output (test_song_finder.TestRobustness.test_no_secret_or_url_in_output)
  Traceback (most recent call last):
    File "/home/runner/work/rubika-agent/rubika-agent/tests/test_song_finder.py", line 359, in test_no_secret_or_url_in_output
      self.assertEqual(out, "")
  AssertionError: 'song_diag soundcloud results_1\\nsong_diag[87 chars]er\\n' != ''
  - song_diag soundcloud results_1
  - song_diag soundcloud_dl error_other
  - song_diag youtube results_1
  - song_diag youtube_dl error_other

  Ran 1016 tests in 18.155s
  FAILED (failures=1, skipped=1)
  ```
  The same job also failed its `Upload real libass subtitle layout matrix PNGs` step because no files matched `/home/runner/work/_temp/subtitle-layout-matrix/*.png`. The unit-test failure above is independently sufficient to block this PR.
- **Decision / deployment:** Stopped after the failed test; no code was changed after the failure and PR #306 was not merged. Deploy Worker is **not needed** because the only changed paths are Python and workflow files and no `src/**` path changed. No workflow was manually dispatched or rerun. No secret, variable, or gate was changed.


## 2026-12-09 — Song diagnostics gated fix PR #306 squash-merged

- **Starting state:** Read `CENTER/CURRENT.md` first. Worked on the existing `rubika-agent/feat/song-diag` branch and existing PR #306; the previous head was `c4e4f319f79007e8f0ff10076801cecf09ea5409`.
- **Exact requested edits:** Verified each of the six OLD anchors occurred exactly once before editing. Made only the six requested replacements/additions across exactly these three files:
  - `agent/source/song_finder.py`: gate `_diag` on `state.get("diag")`, pass `state` to both diagnostic call sites, and initialize the flag only when `SONG_DIAG == "1"`.
  - `.github/workflows/song-download.yml`: add `SONG_DIAG: "1"` next to the existing `YT_COOKIES` environment entry.
  - `tests/test_song_finder.py`: add only `test_diag_codes_only_when_enabled` immediately before the untouched `test_mutagen_missing_is_silent`; no existing test or assertion was changed/weakened.
- **Commit / branch:** Committed and pushed to the same `feat/song-diag` branch: `9e2a9dfb8a2374802e51bd48277802b0285ffba5`, message `fix(song): enable diagnostics only with SONG_DIAG=1`. Its parent is the previous PR head `c4e4f319f79007e8f0ff10076801cecf09ea5409`. Re-read commit diff verified exactly three changed paths and only the requested edits.
- **PR #306:** [feat(song): add safe downloader diagnostics](https://github.com/hosseinasgari898989-dev/rubika-agent/pull/306) was squash-merged on 2026-12-09. Merge commit: `6ca28503e4b5e07389ecf6592540fc3dab56fa30`. PR was re-read as **closed/merged**; `rubika-agent/main` was re-read at the exact same SHA.
- **Seven core checks on exact head `9e2a9dfb8a2374802e51bd48277802b0285ffba5`: all completed with success.**
  - `checks` — **success**, [run #48255799564](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255799564). Unit tests, subtitle tools, Mob X subtitle pipeline, audio decode, speech gate, Worker unit tests and self-test all completed successfully; live Worker smoke and credential verification were skipped by the workflow.
  - `brain-tests` — **success**, [run #48255799484](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255799484).
  - `console-browser-smoke` — **success**, [run #48255799488](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255799488).
  - CodeQL — initially **neutral** because default setup could not find two language configurations; after re-reading the same check, final status was **success**, 0 annotations; [check #148137336278](https://github.com/hosseinasgari898989-dev/rubika-agent/runs/148137336278).
  - `Analyze (actions)` — **success**, [job #148137056222](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255790545/job/148137056222).
  - `Analyze (javascript-typescript)` — **success**, [job #148137056760](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255790545/job/148137056760).
  - `Analyze (python)` — **success**, [job #148137056642](https://github.com/hosseinasgari898989-dev/rubika-agent/actions/runs/48255790545/job/148137056642).
- **DeepSource / external checks:** DeepSource remained **queued**, with 0 check runs and no conclusion at the pre-merge read; no DeepSource alert or PR discussion finding was present in the inspected data. Cloudflare Workers and Pages also remained queued. Per owner instruction, these external pending suites were not represented as successful; all seven core checks above were successful before merge.
- **Deploy Worker:** **Not needed and not run.** The merged commit changes only `.github/workflows/song-download.yml`, `agent/source/song_finder.py`, and `tests/test_song_finder.py`; no `src/**`, `wrangler.jsonc`, or deploy workflow path changed. Re-read `.github/workflows/deploy-worker.yml`: its push trigger is path-limited to `src/**`, `wrangler.jsonc`, and `.github/workflows/deploy-worker.yml`. No Deploy Worker run appeared on the merge SHA.
- **Settings / workflow boundary:** No secret, repository variable, gate, or Worker setting was changed. No workflow was manually dispatched or rerun. The PR's automatic CI ran normally.

## 2026-12-14 — Termux poller test

Termux poller test (owner, Iran IP): a simple Python poller in Termux reads getUpdates from Rubika and forwards each update to the Worker hook (/panel/hook/<hash>/ReceiveUpdate). First run: all forwards returned 403 with body 'error code: 1010' (Cloudflare blocks the default Python User-Agent). With header User-Agent: curl/8.5.0 the Worker answered 200 for NewMessage, RemovedMessage, StartedBot, StoppedBot and UpdatedMessage. The poller skips old history on first start and saves its offset. Owner live result: while the poller was running, the bot answered 'منو' in PV and '/ابزارها' in the group, so Worker -> Rubika replies appear to work from Cloudflare. Incoming messages need the phone poller; outgoing from the Worker apparently does not. GitHub Actions traffic (uploads, channel posts) still needs the bridge. To be re-confirmed in the PR 1 plan. The relay in PR 1 must always send a custom User-Agent. No code on main changed by this test.

## 2026-12-14 — PR #334 merged

PR #334 merged: hook URL now answers 200 to GET/HEAD with a valid hash; POST unchanged; wrong hash and PUT/DELETE stay 404. Cause of the webhook silence since 2026-12-12 08:07 UTC is NOT proven (probably Rubika foreign-IP restriction). No limit changed.

## 2026-12-14 — Rubika notice

Rubika notice (owner relayed, channel @TheMAXRubika): Rubika no longer sends updates to webhooks whose server/location is outside Iran, so bots using webhooks on foreign servers do not receive events. Our evidence matches: after PR #334 (Worker answers 200 to HEAD/GET) and a fresh /panel/setup, Rubika sent 3 HEAD requests (200) but NO webhook POST arrived (Worker logs 09:30-09:52 UTC). The Worker -> Rubika sendMessage direction works. Decision (owner): wait for Rubika to fix it; no Worker polling and no cron change for now. The Termux poller works as a temporary path (needs User-Agent curl/8.5.0); glass-button presses do not appear in getUpdates. Do not rebuild the webhook fix; PR #334 stays (harmless).
