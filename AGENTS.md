# Fast Image Viewer

## Mandatory Project Skill

Use `fast-image-viewer` for all work on this repository: implementation, review, bug fixes, performance, refactoring, tests, UI, documentation, build and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/fast-image-viewer/SKILL.md`.
- Claude Code: `.claude/skills/fast-image-viewer/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Do not combine copies. Resolve references relative to the selected skill directory. If no copy or required reference is accessible, report it explicitly. Read `references/coding-standards.md` in full and the task-specific references.

## Non-negotiable requirements

- Preserve the viewer's primary goal: responsive navigation for large images, no synchronous decoding on the navigation cache-miss path, no regression in existing cache order, timing or worker ownership without evidence and authorization. Keep bitmap ownership safe across display, eviction, replacement and close.
- Use the actual checked-out source, project configuration and tests as truth; distinguish historical proposals and rejected fixes from implemented behavior. Never import project-specific rules from another repository. Preserve all unrelated behavior and user changes.
- The application is net48 x64; portable net10 linked-source tests do not establish Windows/net48, WinForms, GDI+ or performance behavior. Follow explicit static-only constraints; report actual checks, skips and blocked verification honestly.
- Never run destructive file or wallpaper/registry tests against real user data. Preserve existing input, file commands, settings and view modes unless the user requests a change.
- Never commit, push, publish or release without explicit authorization. Keep both technical skill copies byte-identical whenever either is updated. Private NOTES.md is local only: do not copy it to the shared skill, stage it, or include it in public deliveries. Do not modify .gitignore just for these notes.
