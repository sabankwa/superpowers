# Antigravity CLI (`agy`) Tool Mapping

Skills speak in actions ("dispatch a subagent", "create a todo", "read a file"). On the Antigravity CLI (`agy`) these resolve to the tools below.

| Action skills request | Antigravity CLI equivalent |
|----------------------|----------------------|
| Dispatch a subagent (`Subagent (general-purpose):` template) | `invoke_subagent` with a built-in `TypeName` — `self` for full-capability work, `research` for read-only |
| Task tracking ("create a todo", "mark complete") | `update_steps` for live checklists (or a markdown task artifact via `write_file` with `ArtifactMetadata`). **Not** `manage_task`, which manages background processes. |
| Read files (`Read`) | `read_file` |
| Write or edit files (`Write`, `Edit`) | `write_file`, `edit_file` |
| Run terminal commands (`Bash`) | `run_command` (PowerShell on Windows; invoke Git Bash `bash.exe` explicitly for `.sh` scripts) |
| Search files or text (`Glob`, `Grep`) | `run_command` with PowerShell `Get-ChildItem` / `Select-String` (or `rg` if installed) |
| Web search (`WebSearch`) | `search_web` |
| Ask user clarifying questions (`AskUserQuestion`) | `ask_question` (or direct ASD-STE100 prompt text) |
| Personal skills directory (`~/.claude/skills/`) | `~/.gemini/config/plugins/` (cross-runtime alias `~/.agents/skills/`) |
| Project/global rules (`CLAUDE.md`) | `GEMINI.md`, `AGENTS.md` |

## Task tracking

Antigravity has **no todo tool** (`manage_task` manages background
processes — `list`/`kill`/`status`/`send_input` — it is *not* a checklist). Use `update_steps` for live multi-step checklists, or maintain a markdown **task artifact** saved with `write_file` (`ArtifactMetadata`) and updated with `edit_file`.

At the start of any multi-step task, create the task artifact listing every step of
your plan. As you complete each step, edit the artifact to mark it done (`- [x]`).
If the plan changes, update the checklist. Keep it current — it is your source of
truth for what remains; once the conversation gets long, re-read it before starting
each step.
