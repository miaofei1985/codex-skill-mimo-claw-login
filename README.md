# Codex Skill: MiMo Claw Login

This repository publishes the `mimo-claw-login` Codex skill as a reusable package.

## What It Does

The skill signs in to Xiaomi MiMo Studio from exported browser-state files and can:

- verify whether the site session is still valid
- check current MiMo Claw status
- create a free MiMo Claw session when needed
- report remaining time and write screenshots for debugging

## Repository Layout

```text
.
|-- README.md
|-- .gitignore
`-- mimo-claw-login/
    |-- SKILL.md
    |-- package.json
    |-- package-lock.json
    |-- agents/openai.yaml
    `-- scripts/
```

## Skill Folder

The installable skill lives in [mimo-claw-login/SKILL.md](./mimo-claw-login/SKILL.md).

## Setup

Run the bootstrap script once to install runtime dependencies:

```powershell
powershell -ExecutionPolicy Bypass -File .\mimo-claw-login\scripts\bootstrap.ps1
```

## Example

```powershell
node .\mimo-claw-login\scripts\mimo_claw_session.js `
  --cookies "C:\Users\Administrator\Downloads\cookies_20260408_155540.json" `
  --local-storage "C:\Users\Administrator\Downloads\localStorage_20260408_155500.json" `
  --mode create
```

## Notes

- The script expects site-specific exports for `aistudio.xiaomimimo.com`.
- Do not commit exported cookies or localStorage files.
- The script prefers an isolated Playwright browser context over the user's normal Chrome profile.

## License

MIT
