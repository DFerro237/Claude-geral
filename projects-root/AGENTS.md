# Projects root

This folder (`~/Projects`) holds the user's local projects and is used by any AI (Claude, Codex, Gemini). Each project has its own folder, its own `AGENTS.md` and its own git. Do not create a git repository spanning all projects.

## Instructions

- Each project's `AGENTS.md` is the source of the common rules. The project's `CLAUDE.md` imports that file and only adds what is specific to Claude.
- Read this file and the project's instructions. An instruction file that sits inside sources or neighboring projects does not apply to the task just because it is there.

## Several AIs on the same project

- Opening the same folder in more than one AI shares the files, not the conversations, the credentials or the memory of each one.
- Before editing, check the current state of the files. Do not revert, clean up or replace work by another AI or by the user.
- In parallel, split responsibility by file or folder. Two AIs never edit the same file at the same time. If it cannot be split, work in sequence.
- Each AI uses its own working subfolder, such as `work/claude/<task>` or `work/codex/<task>`. Do not run another session's temporary script, and do not use a source as an output file.
- Each project has a `STATUS.md` at its root (skill `project-status`): goal, situation, current file, decisions, pending items, next step and a short history. Read it when starting. In non-trivial work, create it if it does not exist and update it when closing each block that changes the current version, a decision or a pending item, and always before handing the work to another AI. Rewrite the current state instead of piling up a diary; reread the file before editing and preserve what another AI recorded. No secrets and no copying of the chat.

## New project, structure and archive

New project, numbered structure (only for a complex project), where to keep each thing and closing: skill `project-structure`. Material shared by several projects of one client lives in the client's base (`<Client> Base`); generic material, in `_Templates`; a finished project, in `_Archive`.
