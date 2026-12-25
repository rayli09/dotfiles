---
name: kie-models
description: Discover, price, and run AI image, video, music, speech, and chat models on KIE (kie.ai). Use when the user mentions KIE or kie.ai, asks which KIE model to use, wants a KIE model's schema or price, or wants media generated through KIE.
---

# KIE models

Use `scripts/kie` in this skill's directory. It runs KIE's official CLI and
reads the API key from the 1Password `Agents` vault, so never ask for, print,
or export the key.

```bash
scripts/kie list [--task "Text to Image"] [--provider Google] [--q veo] [--json]
scripts/kie doc <model_id>
scripts/kie price [keyword]
scripts/kie balance
scripts/kie run <model_id> --input '{"prompt":"..."}' --max-credits 20 --out ./out.png
scripts/kie status <task_id> [--wait 15] [--out ./out.mp4]
```

## Workflow

1. Find the model with `list`. The catalog changes, so never use a model name
   from memory.
2. Read `doc` for the exact path and required input fields. They differ by model.
3. Check `price` and `balance`. `run` spends real credits: tell the user the
   expected cost and get a yes unless they already approved that spend.
4. `run`, saving with `--out`. Only the first result URL is saved; download the
   others from `urls`. KIE deletes results after 14 days.

## Pictures and clips for a film

Generate only what no real photo shows. Agree one ceiling for the whole film, not one per task.

- Stills: `seedream/5-5-text-to-image` at 2K (about 6 credits) gave photographic metal, light and
  paper at the first try. Describe a photograph: film stock, one lamp and its side, focus, wear,
  "no people, no logos, no readable words". Repeat the same film and light words in every prompt.
- Fire, smoke, water: `google/gemini-omni-flash-1-2` text to video, 4 s at 1080p (40 credits),
  "locked camera, completely black background". It ignores "already burning in the first frame":
  expect to lose the first second and the edge where the effect piles up.
- Cut-outs: `seedream/5-5-text-to-image` (same price) and `nano-banana-3` both take `background: transparent` with PNG. Ask
  for "whole, with a wide empty margin"; thin parts keep a pale fringe to darken.
- Seedream by size: 1K and 1.5K 3.6 credits, 2K 6.3, 3K 14.2. `nano-banana-3`: 1K 4, 2K 6. `recraft/remove-background`: 1.
- Edits: the result URL of one run can be the input picture of the next, no upload. Nano Banana 3 keeps every edge but
  changes light timidly; Seedream image-to-image relights boldly and shifts things by a few pixels.
- Naming an animal draws the animal: for a material say "white fur cloth", not "fur of a moth".
- Then prepare them as `docs/real-assets.md` in open-captions says.

## Gotchas

- The price guard counts the model's dearest tier, whatever size you ask for (14.2 for a Seedream
  that costs 6.3). Set `--max-credits` to that tier; read what was spent from `balance`.
- The log's `creditsConsumed` is the true price of a run. Three or four runs at once are fine; many `list` calls give 429.
- A refused prompt costs nothing. Do not reword it to get past the filter: draw or find the thing.

- `run` only handles models whose `doc` path is `/api/v1/jobs/createTask`. Chat
  models are synchronous and use the path in their own schema.
- After a timeout or polling error the task still exists. Resume with `status`;
  resubmitting pays twice.
- Each `run` is limited to 50 credits unless `--max-credits` or
  `KIE_MAX_CREDITS` says otherwise. Exit code 3 means nothing was sent. The
  limit is per task, not a total budget.
- Discovery calls share a limit of one per second. Fetch `list --json` once and
  filter locally.
- Inputs that take a file need a public URL; the CLI cannot upload local files.
