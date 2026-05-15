# Installation — TechCouncil

Three discrete paths. Pick one.

## 1. Claude Code plugin marketplace

In Claude Code:

```
/plugin marketplace add ojesusmp/TechCouncil
/plugin install techcouncil@techcouncil
```

**Verify:** open a fresh Claude Code conversation, trigger the skill name, and confirm it responds.

## 2. Git clone (manual)

Git does not run install scripts. The copy step is manual.

```bash
git clone https://github.com/ojesusmp/TechCouncil.git
```

POSIX:

```bash
mkdir -p ~/.claude/skills/techcouncil
cp TechCouncil/SKILL.md ~/.claude/skills/techcouncil/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\techcouncil" | Out-Null
Copy-Item "TechCouncil\SKILL.md" "$env:USERPROFILE\.claude\skills\techcouncil\SKILL.md"
```

**Verify SHA-256:**

```bash
sha256sum ~/.claude/skills/techcouncil/SKILL.md
```

```powershell
(Get-FileHash "$env:USERPROFILE\.claude\skills\techcouncil\SKILL.md" -Algorithm SHA256).Hash
```

## 3. npm

```bash
npm install -g @ojesusmp/techcouncil
```

Postinstall copies `SKILL.md` to `~/.claude/skills/techcouncil/`, verifies SHA-256, and refuses to run inside the source repo (`.git` present) unless `TECHCOUNCIL_FORCE_INSTALL=1`.

**Verify:** the postinstall log prints `[install] copied (sha256=…)`.

### Windows quirk

`npm install -g github:ojesusmp/TechCouncil` on Windows + Node 24 + npm 11 may print `MODULE_NOT_FOUND` and exit 1 even though postinstall copied SKILL.md successfully. Verify with SHA-256 above. For a clean exit, use `npm pack github:ojesusmp/TechCouncil` then `npm install -g <generated>.tgz`.

## Uninstall

```bash
rm -rf ~/.claude/skills/techcouncil/
npm uninstall -g @ojesusmp/techcouncil
```

## Troubleshooting

- **Skill not detected** — restart Claude Code; confirm `~/.claude/skills/techcouncil/SKILL.md` exists.
- **Postinstall exits 1 on Windows** — cosmetic; verify SHA-256 to confirm copy succeeded.
- **SHA-256 mismatch** — re-run `npm install`; do not edit the installed SKILL.md.
