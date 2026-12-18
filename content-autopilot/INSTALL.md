# Content Autopilot — install instructions for Claude Code

> You are Claude Code and the user gave you this link to set up Content Autopilot.
> Follow these steps in order. Talk to the user in their language (default Bahasa Melayu).

**Kit source**
- Repo: `https://github.com/fhmishak-93/fhmishak-93.github.io`
- Kit folder inside the repo: `content-autopilot`
  (If the kit is later moved to its own repo, the folder is the repo root: use `.`.)

## 1. Choose the workspace folder
One folder = one business. Ask the user only if it is not obvious:
- **Local (laptop/PC)**: default `~/ContentAutopilot/<business-slug>` (Windows: `%USERPROFILE%\ContentAutopilot\<business-slug>`). If the current folder is already empty or already a workspace (has `autopilot.config.json`), use it.
- **Cloud session (claude.ai/code)**: the workspace is the root of the repository this session opened.
- Agency on your own PC: one folder per client under `~/ContentAutopilot/`.

## 2. Install (or update)
```bash
git clone --depth 1 https://github.com/fhmishak-93/fhmishak-93.github.io /tmp/content-autopilot-kit
bash /tmp/content-autopilot-kit/content-autopilot/scripts/init.sh "<workspace folder>"
rm -rf /tmp/content-autopilot-kit
```
On Windows run these in Git Bash (Claude Code's shell); use a temp folder under the user's home if `/tmp` is not writable.

Re-running these steps on an existing workspace is the **update**: skills and scripts are refreshed, `brand.md`, `autopilot.config.json`, `.env` and posts are kept.

## 3. Open the workspace
The skills are project skills in `<workspace>/.claude/skills/`, so Claude Code loads them when started in that folder.
- If this session is already in the workspace folder: tell the user to restart Claude Code here (or run `/reload` if available) so the new skills load, then run `/autopilot-setup`.
- Otherwise tell the user: `cd "<workspace folder>"` then `claude`, then type `/autopilot-setup`.
- If you can't wait for a restart, read `<workspace>/.claude/skills/autopilot-setup/SKILL.md` and follow it directly from the workspace folder.

## 4. Done
Summarise: where the workspace is, what was installed, and that the next step is `/autopilot-setup`.
