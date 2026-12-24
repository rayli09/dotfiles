# Local skills

- `public-market-signal-research`: personal workflow for the signals project.
- `code-review`: customized Matt Pocock skill; removed the obsolete setup-skill dependency.
- `playwright`: customized OpenAI skill instructions and CLI reference; original helper scripts retained.
- `kie-models`: KIE model discovery, pricing, and generation through KIE's hash-pinned CLI, with the key read from 1Password.
- `college-ps`: composed prose-editing methods adapted for undergraduate personal statements, with admissions sources and public essay studies.

The complete selection is recorded in the root `skills-lock.json`. Custom
sources stay here; the Skills CLI generates runtime copies. After an edit,
refresh the local catalog entry with `skills add`, then test frozen restoration.
See [skill management](../../docs/agents.md). These variants intentionally keep
their public skill names, which are reserved while the local source exists.
