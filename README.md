# Where I Left Off

A small tracker for my projects: where I am (phase and current step), expandable
phases with their steps, and loose ends. White, black and lime.

Live page: published as a private Claude artifact ("Where I Left Off").

## How it works

- `index.html` is the whole app: one page, no build step.
- It runs **inside Claude** (claude.ai or the Claude desktop app). It uses the
  artifact runtime (`window.claude.use(...)`):
  - `db`: stores projects, phases and steps, so they sync across devices and
    Claude can update them in chat ("update my tracker").
  - `desktop`: optional. "Install as desktop app" + "Keep on top" in the Claude
    desktop app.
- Opening `index.html` directly in a browser shows the layout but no data: the
  data lives in the artifact's database, not in this repo.

## Data model (artifact database)

```
projects/{projectId}                 name, next, bigIdea, workflow[], order, updatedAt
projects/{projectId}/phases/{id}     n, title, detail, status: next | current | done
projects/{projectId}/items/{id}      text, done, phase (phase id, or null = loose end), order
```

- "You are here" is computed: the phase with status `current`, and its first
  unfinished step.

## Updating the page

1. Change `index.html` here and commit.
2. Ask Claude to republish it to the same artifact (give it the artifact link),
   or paste the file into a Claude chat and ask it to update the artifact.
