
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
