
## 11. V10 Failure-Chain Breaker (2026-12-03)

**Audit (38 runs, 11-30 → 12-03):** 57 topic attempts, 37 rejected as NOT FEASIBLE after ~11 min each = **7.6 h of 12.4 h** of footage work wasted. In 28 of the 37, the storyboard HAD ≥4 shots; they died afterwards in one-way checks (score < 75: 28, soft at full res: 18, watermark on watch: 14, per-source cap: 14, hi-res fetch failed: 14, same-shot gap: 13, look-alike: 7) and nothing refilled them. The same dead topics came back run after run (no cross-run memory). Wikimedia VP9 sources cost a full decode (ffmpeg ignores `-skip_frame nokey` for VP9: 302–467 s per source).

| Fix | Mechanism (file) |
|---|---|
| Closed-loop storyboard | `footage_first.scout`: when checks leave < 4 shots, RE-PLAN (≤2 rounds) from the still-eligible tiles with the verified shots fixed (`_replan_block`): one vision + one watch call instead of a new 11-min topic. Failed picks, and tiles that break the gap / per-source / look-alike rules against the fixed shots, are removed before the call. |
| Source taint | A source is excluded from spares and re-plans after a hi-res fetch failure, 2 soft-at-full-res shots, or a watermark/logo on watch. |
| Early exits | Storyboard `feasible=false` or < 3 strong shots → stop before hi-res downloads, local checks and the watch call (those outcomes were already final). |
| Crop-aware watch | `shot_index.refine`: for ≥1000p landscape sources the viewer sees a 9:16 strip (~28 % of the width). The model reports burned-in marks as a box (`overlay`); `_overlay_visible` mirrors the real crop/pan math, so a corner watermark is rejected only if it falls inside the strip. Full-frame (sub-1000p band) shots reject any mark. OCR cut inspection + judge still check the final cut. |
| Hi-res retry | `yt_moments.fetch_hires`: one retry (WARP reconnect first if the SOCKS port is down, same identity); yt-dlp runs `--no-quiet` so failures log the real reason. |
| Keyframe-only decode | `shot_index._keyframes_av` (PyAV): VP9/VP8/AV1 keyframe packets only, evenly spaced, 150 s budget (~9× faster than the full decode). H.264 keeps the ffmpeg path. |
| Topic ledger | `topic_ledger.py` → `topic_ledger.json` per channel: footage failures block a topic 30 days (fetch/infra failures 6 h, story-gate failures 3 days); seeded once from the channel's last 10 days of logs; the phase-1 prompt is told which subjects had no usable footage. |
| Observability | `[Footage] time split: gather / index / storyboard / hi-res / checks / watch / re-plan` + drop counters per attempt; `[Timing]` marks at the end of topic selection and each re-plan. |
| Repair exclusion (V10.7) | `run_generate` repair loop: before re-fetching a rejected segment, its current source (credit `video_url` + stock fingerprint) goes into `used_urls`. Mach 7 run: the repair re-picked the same rejected 'futuristic tunnel' Pexels stand-in (vscore 95), because plan cuts are marked used under a footage-plan id, not the stock fingerprint. |
| Cut-off replies (V10.8) | `gemini.generate_text`: `finishReason == MAX_TOKENS` (or an empty reply) → one retry on the same model with double `maxOutputTokens` and `thinkingBudget` 2048. The script call gets 16384 tokens, temperature 0.5 on retries. The 12-03 business run lost its script to 3 truncated JSON replies (thinking tokens count against the output budget). |
| Re-plan never empty (V10.9) | The re-plan prompt inherited "feasible = false if fewer than 4 strong shots": with 1 verified shot and 19 eligible tiles the model returned nothing (12-03 acoustic-levitation run; round 1 put all 6 picks on ONE video against the ≤ 2-per-video rule). Re-plan now always returns its best picks (honest scores filter them); an empty reply is logged as API failure vs model refusal. |
| Title tier first (V10.10) | Thumbnail ranking: a title naming the WHOLE subject always outranks visual scores and is never skipped as "junk". MobileCLIP does not know rare concepts: the 3 real "Snow Roller" videos scored vis 0–0.33 while cars driving on snow scored 1.0, so the cars were downloaded (12-03). Scene-word confusers were tested and rejected (they push the real footage down too). |
| Whole-subject evidence (V10.11) | `footage_first.subject_hit`: a title names the WHOLE subject (1–2 words: all; 3+: head + one more). Used for the thumbnail tier and the phase-1 census (2 points per whole-subject YouTube title, 1 per partial; the census passed "snow rollers" on car-in-snow videos and "plastron effect" on game videos). Not a hard reject: the one feasible topic of 12-03 (Pele's hair) was found through partial matches. |
| Footage-led topics (V10.11) | `topic_ledger` also remembers `feasible` (storyboard carried) and `made` (judge passed) topics, seeded once from 30 days of logs. `proven_hint()` (excluding currently blocked ones) goes into the phase-1 prompt: ≥ 3 of 6 topics must be a NEW non-school angle on a proven-footage subject. The surprise lives in the angle, on a subject cameras love. |
| Model discovery (V10.12) | `gemini._discover_models`: once a day (fleet cache `gemini_models.json`), the API's model list adds new `gemini-X.Y-flash[-lite]` models (full before lite, newest first) and moves unlisted ladder models last. First run found `gemini-3.1-flash-lite-preview` + `gemini-2.5-flash-lite` (extra free quota); TTS/image/omni variants are excluded. Any failure → the static ladder. |
| Watch call budget (V10.13) | `shot_index.refine` stops walking the model list after `SHOT_FINE_CALL_BUDGET_S` (240 s): under "503 high demand" on every model, one watch took 653 s (12-03). The watch only refines in/out; shots keep their planned windows. |
| Judge-repair re-hunt (V10.14) | `footage_first.rehunt`: when the judge rejects segments, ONE fresh hunt runs over YouTube CC + all open archives (Pexels, Pixabay, Commons, NASA, Archive…) for every rejected line, excluding every source the video already used or the judge rejected (`_gather(exclude=…)`). Same indexing (`_index_sources`, shared with `scout`), ONE vision call with per-line slots that carry the judge's reason (`_repair_block`), the same local checks + hi-res + watch. New shots replace only those lines in `output/yt_moments.json` (un-served), so the normal plan cut path cuts them. Lines it cannot fill fall back to the old repair (stock, with the V10.7 exclusion). The V10.6 early stop now fires only when the hunt re-shot fewer than half of a ≥ 60 % rejection. |
| Story gate vs judge (V10.15) | Pele run 12-03: gate 80 (hook 75), judge 55 after a ~40 min render. Re-testing the same script: gate 50 / judge-test 88 (same model): single LLM story scores swing ~30 points, but the NAMED weak lines were stable (lines 2 and 6, scenery, the lines the judge rejected). The gate now (1) fails a script that never says a distinctive subject word (`_subject_named`); (2) confirms a pass with the judge's exact test (`story_audit(avoid=[first model])`, need 70); (3) repairs weak lines named on the first pass once before render. If that repair does not re-pass, the version that passed is kept, with its footage plan restored (`_snapshot_story`), so it never turns a pass into a fail. |
| Named-thing filter (V10.16) | `_gather`: capitalised words in brackets or italics (Latin species names) no longer count as a named place, and titles not naming the topic's place are dropped only when ≥ 3 results name it (`NAMED_FILTER_MIN`). 12-03 jumping-spider run: "(*Phidippus audax*)" in the topic kept 1 of 14 CC videos (the census found 9 whole-subject ones). |
| Spine numbers (V10.17) | The story audit no longer treats numbers in the idea steps as requirements. 12-03 jumping-spider run: the spine said "40 times its body length", the fact-checked narration said six; three repairs looped at story 55 because the fact gate kept correcting the number. |
| Gate never skipped (V10.18) | When no full model answers (daily quota), the pre-render story audit retries on lite Flash models (`story_audit(allow_lite=True)`); the final judge stays full-only. 12-03 trench run: gate skipped → ~40 min render → judge story 45 ("wanders off into trench art"). |
| Surgical story fix (V10.19) | On a judge STORY rejection, `phase2.repair_story_lines` rewrites ONLY the judge-flagged lines (`script_flags`), same word budgets/rules, fact-checked, and re-tests with the judge's story test (≥ 70) BEFORE any re-render. Then: one-take re-voice, re-cut only changed lines (and lines whose voice grew > 0.35 s) from the cached planned shots, reuse all other footage and the music, re-render, re-judge. Once per video. 12-03: three rendered videos were discarded on story 45–55 although the judge named the failing lines. |


**Where it runs.** Oracle E2.1.Micro VM `ubuntu@129.154.242.55` (1 GB RAM, 1/8 OCPU, ap-mumbai-1), fleet dir `/opt/yt-auto-fleet/`. There is one dir per channel: `yt-auto` (science), `yt-auto-ch2` (nature), `yt-auto-ch3` (history), `yt-auto-ch4` (engineering), `yt-auto-ch5` (business). Cron runs `dispatch.sh` every 20 min (CRON_TZ=UTC). GitHub Actions is disabled. Repos are `github.com/nyxxxtech-ai/<repo>` (ch5 branch `main`, the others `master`). Local working copies live at `/root/yt-auto*`. The SSH key is local only. The same VM hosts other projects (WhatsApp node app, auto-apply job; never touch `auth_info_guri`). `frappe-school-erp-micro` must not be touched. Free tier forever: no PAYG / billing upgrades.

**Deploy procedure (never edit live files in place).**
1. Edit `/root/yt-auto`, then `cp` the changed files to `/root/yt-auto-ch2..5` (code files are identical across channels; PROJECT.md differs, so append, don't overwrite).
2. In each repo, `git commit` (end with the Co-Authored-By / Claude-Session lines), then push with `NYX_GH_TOKEN` from `/root/local_env.sh` as a Basic auth header.
3. Stage: `rm -f staging/<repo>/.ready; mkdir -p staging/<repo>/pipeline`, `scp` the changed files (run_generate.py goes in the staging root), `py_compile`, remove `__pycache__`, then `touch .ready` LAST.
4. The dispatcher applies staging only while the fleet is idle. Every deploy resets verification.
5. `dispatch.sh` itself is deployed atomically: write `.new`, run `bash -n`, then `mv`. The repo copy is `scripts/oracle/dispatch.sh`.

**PUBLISHING APPROVED (owner, 2026-12-03 ~17:20 UTC): automatic YouTube publishing ON for all 5 channels.** `.v6_verified` is created by `/opt/yt-auto-fleet/enable_publish_after_deploy.sh` (one-shot) as soon as the pending staged deploys (V10.20–V10.23) are applied. Every later staged deploy deletes `.v6_verified` by design (`dispatch.sh` line ~89). The owner's approval stands, so after any future deploy, re-create `.v6_verified` once the new code has passed a verification run (or run the same one-shot pattern). Every upload still requires judge PASSED ≥ 85 with no failed segments, plus the black-screen QC.

**Verification / publishing gate.** Every deploy forces no-upload verification runs (round-robin over channels). A PASSED video is archived to `/opt/yt-auto-fleet/demos/` (newest 15 kept). **Publishing stays OFF until the owner explicitly approves** (creating `/opt/yt-auto-fleet/.v6_verified`); never create it without their OK. Never bypass QC (black-screen detector, Judge AI). Do not hand-start or kill runs unless the owner asks.

**Owner preferences (memory).** Natural, conversational narration with ONE connected idea (cause → effect). No school-level topics. No AI slop / generic colours / stand-in footage. Demos must be the pipeline's own passed output. Each demo gets an honest virality/value critique. Fix things surgically, not by rewriting.

**Pipeline flow (one run).**
1. Phase 1 topic: LLM batch → novelty filter → census (`open_sources.footage_census`) → topic ledger (`topic_ledger.py`: blocks dead topics, steers to proven-footage subjects).
2. `footage_first.scout`: `_gather` (YouTube CC search → thumbnail probe `yt_moments.thumb_probe` → analysis downloads; open archives) → `_index_sources` (junk gate, shot index) → Gemini vision storyboard → early exits → hi-res fetch → local checks → watch (`shot_index.refine`, crop-aware overlay check) → spare promotion → closed-loop re-plan (≤ 2 rounds).
3. Phase 2 script: spine, creative director, fact gate, table read, story gate (`_story_gate`: hook/value/story + confirm + named-subject check + weak-line repair).
4. Phase 3 TTS (one take) → Phase 4 cut planned shots (`precision_broll` → `yt_moments.clip_for_segment`) → Phase 5 captions/motion graphics → Phase 6 music → Phase 7 assembly.
5. Judge (`judge.review_video`: per-segment vision + story audit), then repair:
   - STORY rejection → `phase2.repair_story_lines` (V10.19 surgical fix).
   - FOOTAGE rejection → `footage_first.rehunt` (V10.14 fresh hunt), then stock fallback.
   - Fail-fast when most segments failed and the hunt found nothing.
6. `judge_only.py` resumes when the judge was unavailable.

**Today's versions V10–V10.19:** all described in the table rows above. Deployed live: up to V10.17 (applied 15:40). **Staged, not yet live: V10.18 (lite fallback for the pre-render story audit) and V10.19 (surgical story fix + novelty list-reply fix).** They apply when the current engineering run (crawler-transporter, started 15:42) ends. All of these were verified offline with mocks (scratch tests) and by a compile+import integration check of the staged bundle on the VM. The first LIVE exercise of the re-hunt and of the story fix has NOT happened yet: watch the logs for `[Rehunt]` and `[StoryFix]`.

**STATUS SNAPSHOT 2026-12-03 17:41 UTC (latest).**
- LIVE on all 5 channels since 17:40: everything up to V10.24 (re-plan, ledger, thumbnail probe, re-hunt, surgical story fix, hook rewrite, punch-in, amber accents, 5° cards, fit band, model discovery). Nothing staged.
- PUBLISHING ON since 2026-12-03 17:40:25 UTC (`.v6_verified`, owner approval). The 17:40 science run was still picked as a no-upload verification run; uploads start from the next judge-passed run. Any future staged deploy deletes `.v6_verified`: re-create it after the new code passes a verification run.
- Last results: 16:51 crawler (ch4) PASSED 97 (in demos/; "five degree" claim likely wrong, its fact/story checks were skipped by quota). 17:36 Singapore sand (ch5) failed the pre-render story gate (hook 40–50; score noise 70 → 45 → 52; ran before the V10.24 hook rewrite).
- First live checks to do: `[StoryGate] hook ... rewritten`, `[StoryFix]`, `[Rehunt]`, `punch-in` in the next logs; the first real uploads (run_publish logs).
- Remaining work: rare-topic bias; afternoon Gemini quota exhaustion; story-score noise (consider averaging 2 audits); no alerting; watermark-from-thumbnails; storyboard-sprite section downloads; a fuller motion-graphics pass.

**Open issues / next steps (priority order).**
1. Watch the first live `[StoryFix]` / `[Rehunt]` runs. Check that re-voiced durations fit the re-cut shots and that `served` release works (`output/yt_moments.json`).
2. Gemini free-tier quota is exhausted in the afternoon (UTC). Fact gate, story gate and Lyria get skipped and the judge may be unavailable. Daily reset is around 08:00 UTC. Model discovery (`gemini_models.json`) adds new free models daily.
3. Hooks often give the answer away (jumping-spider run: hook 45 after 2 repairs). Consider a dedicated hook rewrite in the gate.
4. Topics still lean to rare phenomena. Monitor whether `proven_hint` steering raises the feasible rate (`grep "storyboard .* FEASIBLE" logs`).
5. Pass rate today: no new passed demo since 01:39 UTC (the most recent demos are science candle 0139 and business Hormuz 0054). Failures moved from footage to story; V10.15/18/19 target that.
6. Not built: alerting (no notification if the fleet stops producing); a deterministic watermark detector from thumbnails; section downloads via storyboard sprites (`open_sources.yt_storyboard_frames` / `yt_download_section` exist, unused).

**Useful commands.**
- `ssh ubuntu@129.154.242.55 'tail -20 /opt/yt-auto-fleet/logs/dispatcher.log'`
- Latest run log: `ls -t /opt/yt-auto-fleet/logs/*_short.log | head -1`
- Grep markers: `[Footage] time split`, `re-plan`, `[StoryGate]`, `[StoryFix]`, `[Rehunt]`, `[Judge AI] Score`, `[Ledger]`, `thumbnail probe`.

| Subject punch-in (V10.20) | `yt_moments._cut`: when the storyboard says the subject sits low (`subject_y` ≥ 0.62) in a sharp source (≥ 1000p, never the fit band), scale up to 1.3× more and crop around the subject vertically instead of the frame centre; `_subject_canvas` follows the same window so callouts stay on the subject. 12-03 crawler demo: the last two shots were ~75 % empty sky. |
| Colour (V10.21) | `look_engine`: palettes `cobalt_print` and `blueprint` used UI blue (#3D6BF2/#4C8BF5) as the headline accent, which reads as generic AI colour and is low contrast on grey industrial footage (crawler demo hook "BUBBLES VS LASERS"). Headline is now warm amber, secondary a muted cyanotype blue (#5E7FA8/#6F93B8). |
| Card wording (V10.22) | `stat_card_events`: "5 DEG INCLINE" -> "5° INCLINE" (the crawler demo card showed the abbreviation, counting up 2 -> 5 in UI blue; the colour is fixed by V10.21). |
| Fit band (V10.23) | Sub-1000p sources (archival): the blurred fill behind the sharp band was brightness -0.30 / saturation 0.6 and read as black bars (crawler demo Saturn V shot). Now -0.16 / 0.82, band height 0.56 × screen (`FIT_BAND_H`; 720p source ≈ 1.5× upscale). |
| Hook rewrite (V10.24) | Story gate: when `hook_score` < 60, `_hook_rewrite` asks for 3 hooks that open the question WITHOUT the payoff; a local spoiler check (`_spoiler_words`: distinctive idea/mechanism words, never numbers, the first beat or the subject) rejects options that say the most distinctive mechanism word or ≥ 2 mechanism words; the first clean, non yes/no option replaces line 0 and is re-tested. Jumping spider (hook 45 after 2 generic repairs): "uses hydraulic legs" rejected, "jumps fifty times its length with almost no leg muscle" chosen. |
## 12. AGENT HANDOFF — state as of 2026-12-03 16:50 UTC (read this first)

**Where it runs.** Oracle E2.1.Micro VM `ubuntu@129.154.242.55` (1 GB RAM, 1/8 OCPU, ap-mumbai-1), fleet dir `/opt/yt-auto-fleet/`. There is one dir per channel: `yt-auto` (science), `yt-auto-ch2` (nature), `yt-auto-ch3` (history), `yt-auto-ch4` (engineering), `yt-auto-ch5` (business). Cron runs `dispatch.sh` every 20 min (CRON_TZ=UTC). GitHub Actions is disabled. Repos are `github.com/nyxxxtech-ai/<repo>` (ch5 branch `main`, the others `master`). Local working copies live at `/root/yt-auto*`. The SSH key is local only. The same VM hosts other projects (WhatsApp node app, auto-apply job; never touch `auth_info_guri`). `frappe-school-erp-micro` must not be touched. Free tier forever: no PAYG / billing upgrades.

**Deploy procedure (never edit live files in place).**
1. Edit `/root/yt-auto`, then `cp` the changed files to `/root/yt-auto-ch2..5` (code files are identical across channels; PROJECT.md differs, so append, don't overwrite).
2. In each repo, `git commit` (end with the Co-Authored-By / Claude-Session lines), then push with `NYX_GH_TOKEN` from `/root/local_env.sh` as a Basic auth header.
3. Stage: `rm -f staging/<repo>/.ready; mkdir -p staging/<repo>/pipeline`, `scp` the changed files (run_generate.py goes in the staging root), `py_compile`, remove `__pycache__`, then `touch .ready` LAST.
4. The dispatcher applies staging only while the fleet is idle. Every deploy resets verification.
5. `dispatch.sh` itself is deployed atomically: write `.new`, run `bash -n`, then `mv`. The repo copy is `scripts/oracle/dispatch.sh`.

**Verification / publishing gate.** Every deploy forces no-upload verification runs (round-robin over channels). A PASSED video is archived to `/opt/yt-auto-fleet/demos/` (newest 15 kept). **Publishing stays OFF until the owner explicitly approves** (creating `/opt/yt-auto-fleet/.v6_verified`); never create it without their OK. Never bypass QC (black-screen detector, Judge AI). Do not hand-start or kill runs unless the owner asks.

**Owner preferences (memory).** Natural, conversational narration with ONE connected idea (cause → effect). No school-level topics. No AI slop / generic colours / stand-in footage. Demos must be the pipeline's own passed output. Each demo gets an honest virality/value critique. Fix things surgically, not by rewriting.

**Pipeline flow (one run).**
1. Phase 1 topic: LLM batch → novelty filter → census (`open_sources.footage_census`) → topic ledger (`topic_ledger.py`: blocks dead topics, steers to proven-footage subjects).
2. `footage_first.scout`: `_gather` (YouTube CC search → thumbnail probe `yt_moments.thumb_probe` → analysis downloads; open archives) → `_index_sources` (junk gate, shot index) → Gemini vision storyboard → early exits → hi-res fetch → local checks → watch (`shot_index.refine`, crop-aware overlay check) → spare promotion → closed-loop re-plan (≤ 2 rounds).
3. Phase 2 script: spine, creative director, fact gate, table read, story gate (`_story_gate`: hook/value/story + confirm + named-subject check + weak-line repair).
4. Phase 3 TTS (one take) → Phase 4 cut planned shots (`precision_broll` → `yt_moments.clip_for_segment`) → Phase 5 captions/motion graphics → Phase 6 music → Phase 7 assembly.
5. Judge (`judge.review_video`: per-segment vision + story audit), then repair:
   - STORY rejection → `phase2.repair_story_lines` (V10.19 surgical fix).
   - FOOTAGE rejection → `footage_first.rehunt` (V10.14 fresh hunt), then stock fallback.
   - Fail-fast when most segments failed and the hunt found nothing.
6. `judge_only.py` resumes when the judge was unavailable.

**Today's versions V10–V10.19:** all described in the table rows above. Deployed live: up to V10.17 (applied 15:40). **Staged, not yet live: V10.18 (lite fallback for the pre-render story audit) and V10.19 (surgical story fix + novelty list-reply fix).** They apply when the current engineering run (crawler-transporter, started 15:42) ends. All of these were verified offline with mocks (scratch tests) and by a compile+import integration check of the staged bundle on the VM. The first LIVE exercise of the re-hunt and of the story fix has NOT happened yet: watch the logs for `[Rehunt]` and `[StoryFix]`.

**Open issues / next steps (priority order).**
1. Watch the first live `[StoryFix]` / `[Rehunt]` runs. Check that re-voiced durations fit the re-cut shots and that `served` release works (`output/yt_moments.json`).
2. Gemini free-tier quota is exhausted in the afternoon (UTC). Fact gate, story gate and Lyria get skipped and the judge may be unavailable. Daily reset is around 08:00 UTC. Model discovery (`gemini_models.json`) adds new free models daily.
3. Hooks often give the answer away (jumping-spider run: hook 45 after 2 repairs). Consider a dedicated hook rewrite in the gate.
4. Topics still lean to rare phenomena. Monitor whether `proven_hint` steering raises the feasible rate (`grep "storyboard .* FEASIBLE" logs`).
5. Pass rate today: no new passed demo since 01:39 UTC (the most recent demos are science candle 0139 and business Hormuz 0054). Failures moved from footage to story; V10.15/18/19 target that.
6. Not built: alerting (no notification if the fleet stops producing); a deterministic watermark detector from thumbnails; section downloads via storyboard sprites (`open_sources.yt_storyboard_frames` / `yt_download_section` exist, unused).

**Useful commands.**
- `ssh ubuntu@129.154.242.55 'tail -20 /opt/yt-auto-fleet/logs/dispatcher.log'`
- Latest run log: `ls -t /opt/yt-auto-fleet/logs/*_short.log | head -1`
- Grep markers: `[Footage] time split`, `re-plan`, `[StoryGate]`, `[StoryFix]`, `[Rehunt]`, `[Judge AI] Score`, `[Ledger]`, `thumbnail probe`.
---

## 13. V10.25 End-to-End Reliability, Reject-Memory & Upload Fixes (2026-12-04)

### Audit Findings (`2026-12-03 19:20 UTC` -> `2026-12-04 14:23 UTC`)
The fleet WAS enabled (`.v6_verified` active, all 5 YouTube OAuth tokens `ok`) but **6 of 7 completed Dec 4 runs exited `rc=1`** (`ch4 @05:20Z` `5swxkwocRBc` was the only pass at Judge `97/100`):
1. **Reject memory / `topic_ledger.py` & `run_generate.py` blind spots**: `run_generate.py` marked topics `"feasible"` immediately after `scout()` and never wrote `"infeasible"`, `"judge_fail"`, `"story_fail"`, or `"qc_fail"` when downstream Judge/StoryFix/Surgical/QC rejected the finished video. Dead rendered subjects (`gold bars`, `Microwave Toothpick Plasma`) remained `"feasible"` in `proven_hint()`, steering Phase 1 back to failing subjects; adopted `_alternates` were also not appended to `published_topics.json`.
2. **StoryGate & `_plain_ok` deadlocks (`phase2_script.py`)**: `_plain_ok` (`<= 5.9` avg letters, `<= 3` words `>= 8` chars) rejected natural technical rewrites across `TableRead`, `StoryGate`, `FactGate`, and `StoryFix` (`ch1` microwave, `ch2` cuttlefish, `ch3` Masada). `_story_gate` also burned attempts on `_hook_rewrite` + `continue` (skipping body-line repair and introducing ungrounded claims) and failed to deterministically catch mid-script `?` lines (`Line 3` upward inflection on `ch1`).
3. **Generic-subject hijack, `Rehunt` `0/X`, & banned-source recycling (`footage_first.py`, `yt_moments.py`, `vision_match.py`)**: Overly generic subjects (`"water droplets"`) pulled unrelated experiments (`Kelvin Thunderstorm 40kV`); `retarget` ran even at `topic_match=45`; `rehunt()` searched `tg["shows"]` (the rejected clip's description) instead of `tg["line"]`/`broll_query`; `yt_moments.spare_for_segment(..., allow_repeat=True)` recycled Judge-rejected YouTube IDs; `_heuristic_frame_check` rejected sharp shallow-DoF macro stock (`lap=0.81`).
4. **Judge / Best-of / Long-form / Concurrency (`judge.py`, `run_generate.py`, `gemini.py`)**: `_KeyPool` lacked thread locking so parallel Judge threads hit the same key slot simultaneously on `503`/`429`; `main._best` did not restore `_best_video.mp4` and best `report` before `surgical_repair_and_reverify`; long-form `ThreadPoolExecutor` caused duplicate clip races (`pixel diff 0.1`); `vision_match.py` used a static model list instead of `rotate_models()`.
5. **Meta IG Upload (`phase12_meta.py`)**: `uguu.se` DNS failed (`NXDOMAIN`) and `tmpfiles.org/dl` redirected to HTML (`2207085`).

### V10.25 Fixes Applied (All 5 Repos)
| File | V10.25 Fix |
|---|---|
| `pipeline/topic_ledger.py` | Failure outcomes supersede prior speculative `"feasible"` entries; added `judge_fail` (21d) & `qc_fail` (3d); added `blocked_subject()` (`>=2` recent footage/judge fails without `"made"` win); `proven_hint()` prioritizes `"made"` and excludes any subject whose latest failure is newer than its latest win; trailing `\n` on writes. |
| `pipeline/phase1_topics.py` | Filter `_alternates` through `topic_ledger.blocked()`; added `record_published_topic()` called after `scout`/retarget adoption. |
| `pipeline/phase2_script.py` | Relaxed `_plain_ok()` to exempt domain/topic stems and allow everyday 8–9 letter words while still blocking thesaurus bloat; fixed `_story_gate()` so `_hook_rewrite` runs at most once without starving body-line repair, includes `premise_correction`, validates facts, and deterministically flags mid-script trailing `?` lines; added retry + `?` guard in `repair_story_lines()` (`[StoryFix]`); synced `FactCheck` `premise_correction` (`premise_ok=False`) into `topic["topic"]`, cleared stale draft `idea`/`spine`, and injected `VERIFIED FACT CORRECTION` into `_ensure_spine`, `regen_prompt`, `rewrite_prompt`, `_table_read`, `_story_gate`, and `repair_story_lines()` (eliminating `FactGate` vs `TableRead`/`StoryGate` loops, e.g. `ch3` `170003Z`); separated `_plain_ok` vs `_on_story` reject log reason in `_final_fact_gate`. |
| `pipeline/footage_first.py` | Anchor generic-only subjects (`subj_st <= _GENERIC_STEMS`) with distinctive topic nouns in `_gather()`; calibrated `RETARGET_MIN_MATCH=35` (from `55`, which rejected valid retargetable `topic_match=40-45` wildlife/engineering footage on `ch2`/`ch4`) and added early `< 35` exit right after storyboard before spending hi-res/`watch` time; build `rehunt()` queries from `tg["line"]` / `broll_query`, log dropped picks cleanly, `REHUNT_MIN_SCORE=70`. |
| `pipeline/yt_moments.py` | Persist Judge-rejected IDs via `ban_sources()` so `clip_for_segment()` / `spare_for_segment()` never recycle rejected videos; cache `bars_crop()` once per cut. |
| `pipeline/judge.py` | `JUDGE_SEG_MIN` (`72`) for per-segment threshold while keeping `Mismatch`/`Slop` strict and overall pass bar `>= 85`. |
| `pipeline/vision_match.py` | Added 4x4 cell peak-sharpness check to `_heuristic_frame_check` so crisp shallow-DoF macro stock passes; switched model loops to health-sorted `rotate_models()`. |
| `pipeline/gemini.py` | Added `threading.RLock()` to `_KeyPool` + immediate `_idx` rotation in `get_available_key()` to eliminate multi-thread key collisions. |
| `pipeline/phase12_meta.py` | Switched `_ig_upload_reel()` to Meta native direct binary upload (`upload_type=resumable` -> `rupload.facebook.com/ig-api-upload/v22.0`), keeping temp-host URL only as fallback (removed dead `uguu.se`). |
| `run_generate.py` | Record terminal ledger outcomes (`story_fail`, `infeasible`, `judge_fail`, `qc_fail`, `infra`); guard retarget `angle` via `validate_topic_boundary()` + `is_duplicate()` before ledger `"feasible"`; record adopted alternates in `published_topics.json`; persist corrected `topic.json` + record both original/corrected topics on `story_fail`; call `yt_moments.ban_sources()` on Judge rejections; refresh `_build_review_metadata()` per Judge attempt (ignoring `yt_moments` raw titles); sync `main._best` (`_best_video.mp4` + `report`) before `surgical_repair`; default `BROLL_LONG_WORKERS=1` to eliminate long-form duplicate clip races & OOM. |

### Live Verification & Operational Notes (2026-12-04)
- **Live V10.25.1 findings (`15:40Z–18:00Z`)**:
  - `ch2 @15:40Z` (`rc=1`, `4384s`): confirmed `topic_ledger.py` working (`cookiecutter shark`, `sperm whale`, `mantis shrimp`, `osprey`, `chameleon` all recorded `infeasible`), and surfaced `RETARGET_MIN_MATCH=55` rejecting `topic_match=40` retargetable wildlife footage (after wasting ~300s/topic on hi-res/watch). Fixed in **V10.25.2** (`RETARGET_MIN_MATCH=35` + early pre-hi-res abort + retarget duplicate/boundary guard).
  - `ch3 @17:00Z` (`rc=1`, `2996s`): Roman Lorica Segmentata `FactCheck` corrected premise (`copper alloy for corrosion resistance`), while `Spine`/`TableRead`/`StoryGate` kept evaluating against the uncorrected myth (`story 25-45/100`), creating a 4-round `FactGate` vs `StoryGate` deadlock and logging `"not plain speech"` on `_on_story` skips. Fixed in **V10.25.2** (`premise_correction` propagated end-to-end).
- Remaining external credential issue (non-blocking for YouTube): `THREADS_ACCESS_TOKEN` / `THREADS_USER_ID` returned OAuth `190` on `ch4 @05:20Z` — refresh Meta Threads env credentials separately when updating social tokens.
