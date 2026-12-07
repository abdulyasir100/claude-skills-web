Vendored from https://github.com/Nutlope/hallmark @ 04977e1 (v2.0.0, MIT) on 2026-11-16; adopted by the owner 2026-11-17.
Removed: scripts/install.mjs, install-hook.mjs, lint-hook.mjs (edit settings.json / add a PostToolUse hook),
imagegen.mjs (paid Together AI API), agents/ (Codex), tests. Description narrowed to fire only on "Hallmark".
Scanned with SkillEvaluator v0.9.0 security-scan: all HIGH findings false positives (SSRF refusal list, a photo
caption, "never edit codex config", files too big to scan fully). Delete this folder to uninstall.
Theme pictures (references/themes/*.jpg, 50 files) fetched from the same commit 04977e1, each checked against its git blob sha.
