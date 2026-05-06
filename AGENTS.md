# my-classroom-tools Codex Guide

## Project

This repository is for classroom tools and small teaching utilities.

Primary workspace:

`G:\google Web Box\my-classroom-tools`

Obsidian work log:

`G:\google Web Box\Obsidian\2nd Brain\my-classroom-tools\工作紀錄.md`

GitHub repo:

`https://github.com/c97060009-glitch/my-classroom-tools`

Firebase project:

`my-construction-tools`

## Working Rules

- Build tools under `tools/<tool-name>/`.
- Keep reusable documentation under `docs/`.
- Do not commit `.codex/`, `.claude/`, `.env`, keys, credentials, or tokens.
- Prefer simple static web tools unless the user asks for a backend.
- For Firebase work, use only the approved test collection or explicitly agreed collections.
- For Gemini API work, never place the API key in frontend HTML, GitHub, or Obsidian.

## Shutdown Flow

When the user asks to finish, close, wrap up, or says `收工` while working in this repo:

1. Summarize the work completed and any remaining risks.
2. Update the Obsidian work log.
3. Run:

```bash
bash ~/codex-tools/shutdown.sh "<clear commit message>"
```

4. Report whether GDrive, Obsidian, and GitHub were updated.
