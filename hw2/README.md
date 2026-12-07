# Homework 2: Media Agent (Byte Brew coffee ad)

A hybrid media agent: plan -> keyframe (Sana) -> judge (vision LLM) -> regenerate on RETRY -> video (Wan2.2 I2V) -> check.
Built on the Module 2 course code (`review_loop.py`, `video_tool.py`, `tools.py`, `tracing.py`).

## Files

| Path | What it is |
| --- | --- |
| `brief.yaml` | The Byte Brew brief from the homework |
| `fixture_keyframe.png` | Keyframe that breaks the brief on purpose (cup cut off at the edge, developer typing instead of sipping). Expected verdict: `RETRY` |
| `rubric_v2.yaml`, `rubric_v3.yaml` | My rubrics (see "Changes to the course code") |
| `code/review_loop.py`, `code/models.py` | The two course files I changed |
| `fixture_run/` | Run `20261207T102451Z-ecd7`: fixture as attempt 1 -> `RETRY`, regenerated -> `PASS`. Video denied on purpose (`--approve-video`, answer N). Not counted in cost |
| `main_run/` | Run `20261207T104248Z-adc8`: the normal run with the video. `events.jsonl`, `metrics.json`, keyframe, `video.mp4` |

## Recovery from the fixture (`fixture_run/events.jsonl`)

- Attempt 1 (fixture): `RETRY` (rubric v2)
- Attempt 2 (new keyframe from Sana): `PASS`
- Stop reason: `video_denied` (the video was not requested, on purpose)

## Normal run (`main_run/`)

- 1 keyframe attempt, judge `PASS` (rubric v3), 1 video, 8 steps (model requests + tool calls)
- Stop reason: `done`

## Cost per video (main run)

GPU rate: $2.07/h (H100 preemptible price snapshot). Token price: $0.10 / 1M input, $0.30 / 1M output (Nebius Token Factory list price).

| Step | Calculation | USD |
| --- | --- | --- |
| Keyframe (Sana) | 1.188 s x $2.07/h | 0.00068 |
| Video (Wan2.2) | 56.892 s (submit -> completed) x $2.07/h | 0.03271 |
| LLM (planner + tool calls) | 3730 in + 1021 out tokens | 0.00068 |
| Judge | 1013 in + 264 out tokens | 0.00018 |
| **Total marginal** | | **0.0343** |

`metrics.json` shows $0.0334 because I did not pass `--llm-price-in/--llm-price-out`, so LLM and judge events have `cost_usd = 0`. I added the token costs by hand from the token counts in `events.jsonl`.
Rejected share: 0% (no rejected keyframe in the normal run). Most expensive step: video.
Startup, readiness wait and idle time of the Endpoints are fixed costs and are not included.

## Does the video match the brief?

The video matches the brief (a developer at a desk at night takes a first sip and relaxes, with no logos or readable text), but the hands deform during the motion, which the keyframe judge could not catch because it only saw a still frame.

## Agent, workflow or hybrid?

Hybrid. The stages (plan, keyframe, judge, video) and the guards (3 keyframe attempts, 2 video attempts, budget guard, video gate) are fixed in code, so the model can never spend GPU money on its own. The LLM works inside the stages: the planner writes the prompts and the judge scores the keyframe against the rubric.

## Changes to the course code

1. `models.py`: the pinned model IDs no longer existed on Token Factory. LLM -> `Qwen/Qwen3-30B-A3B-Instruct-2507`, judge -> `google/gemma-3-27b-it`.
2. `review_loop.py`, planner instructions: never write the product or brand name, plain white cup with no writing, laptop screen dark or facing away, no text/logos/code. Sana was drawing "Byte Brew" on the cup and code on the screen, and the judge correctly rejected those keyframes.
3. `review_loop.py`, judge prompt: "use exactly these criterion ids". The judge sometimes returned `must_show_1` instead of `must_show`, the code found no criteria and returned `WEAK`.
4. `review_loop.py`: a debug `print(reply.criteria)` that shows the judge's per-criterion scores.
5. `rubric_v2.yaml`: the `shot` criterion is judged from the still frame only (always assessable). With v1 the loop stopped with `WEAK` on the fixture: the shot describes an action over time, and a still frame can not show it.
6. `rubric_v3.yaml`: the keyframe checks the start of the shot (developer with the cup in hand or raised); "takes the first sip and relaxes" moved to the `video_only` criterion `motion`. With v2 three keyframes in a row got `RETRY` ("not relaxed") and the run ended with `attempts_exhausted`.

Notes: `ffprobe` was not installed, so the video duration check was skipped. The judge is an LLM and not fully deterministic: the same fixture and rubric v2 gave `WEAK` once and `RETRY` once.
