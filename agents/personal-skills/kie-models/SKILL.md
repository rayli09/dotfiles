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

## Gotchas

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
