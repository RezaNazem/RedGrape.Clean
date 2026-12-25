# Repository guidance for OpenCode

This repository is a .NET Clean Architecture template. Keep agent work focused and low-noise.

## Token-saving rules
- Prefer targeted reads (`grep`, `glob`, then `read`) over opening large directories or files.
- Read only the files needed for the current task.
- Summarize findings briefly; avoid restating file contents unless necessary.
- When inspecting multiple independent files, read them in parallel.
- Do not re-read files that have already been inspected unless the context changed.
- Use precise file paths in responses.

## Working style
- Preserve the existing template structure and naming unless the user asks for a change.
- Treat `working/content/RedGrape.Clean.Template/` as the main source of template code.
- `working/RedGrape.Templates.csproj` controls packing and template metadata.
- Avoid destructive actions unless explicitly requested.

## Good first checks
- `README.md` for package usage.
- `working/RedGrape.Templates.csproj` for packaging settings.
- `working/content/RedGrape.Clean.Template/` for actual template source.

## Response style
- Be direct and concise.
- If a question can be answered from the repo, answer it rather than asking for clarification.
- If a decision is required, ask only the minimum necessary question.
