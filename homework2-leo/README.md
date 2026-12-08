# Homework 2: Media Agent (Production AI Agents for Generative Media)

DataTalks.Club x Nebius, Module 2. The agent starts a GPU Endpoint or a Job, makes keyframes for
Leo's birthday card (red bicycle), and a separate judge checks images against a brief.

## Answers

| Q | Answer | How |
|---|--------|-----|
| Q1 | 3 | `start_endpoint`, `generate_image`, `stop_endpoint` (Endpoint stopped, `finally: stop_endpoints()`) |
| Q2 | 4 | The call with 6 prompts was refused with `ModelRetry` (no Job); the retry used 4 prompts: `len(options) == 4` |
| Q3 | $0.03 | `seconds = 210.4`; `210.4 / 3600 * 2.07 = $0.121`; `/ 4 = $0.030` per image |
| Q4 | 2 | Brief with only "people or faces": 2 of 3 images got PASS (the signed image was let through) |
| Q5 | 15 | Full brief, 5 runs on each of 3 images: 15 of 15 verdicts match the reference |
| Q6 | 2 | `Card(max_batches=1)`: 2 reviews, both RETRY, `card.clips is None`, no video |

## Notes

- `module2/03-gpu-tools.ipynb`: Q1-Q3 (Sana Endpoint, then a Job with keyframes). `IDEA` is Leo's card.
- `module2/04-judge-loop.ipynb`: Q4-Q6 (judge on 3 test images, replayed review-and-retry loop).
- Judge model: `zai-org/GLM-5.3-Flash` (`MODEL_NAME`). Its verdicts are not fully stable: in one
  earlier run it rejected the good image, claiming a doodle in the snow.
- A signature in the corner (the judge read it as "LISA 24", "ISW"...) is the kind of detail
  the judge catches only when the brief forbids text. Q4 shows what happens when it doesn't.
- Sana added a small signature to 2 of the 4 Job keyframes despite "no text" in the prompt.
- On WSL, `aws s3 cp` into a Windows folder exits with code 2 (it can't set the file's modified
  time). I wrapped `s3()` in the notebook to accept that code; the files are copied correctly.
- All Endpoints and Jobs were stopped and cleaned up (`nebius ai endpoint list`, `nebius ai job list`).

## Run it

Copy `.env.example` to `.env` and fill in `NEBIUS_API_KEY` and `BUCKET`. The `.env` is not in this repo.
The 2.4 notebook also needs the course's `judge-fixtures/` folder.
