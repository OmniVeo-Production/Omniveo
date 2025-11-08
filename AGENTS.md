# Repository Guidelines

## Project Structure & Module Organization
- All contributor-facing content lives in `.claude/agents/`. Each Markdown file defines one Claude agent, beginning with YAML front matter (`---`) that must be preserved.
- Reference highlights: `omniveo-admin-specialist.md` (Next.js admin work), `omniveo-webapp-specialist.md` (React/Vite learner app), `omniveo-supabase-specialist.md` (database and edge functions), `omniveo-video-agent-specialist.md` (Python LiveKit tutor), `omniveo-electron-specialist.md` (desktop client), and `omniveo-research-analyst.md` (cross-repo analysis).
- Local overrides and permissions are stored in `.claude/settings.local.json`. Do not hard-code credentials elsewhere in the repo.

## Build, Test, and Development Commands
- No build tooling ships with this repository. Preview edits with standard Markdown viewers or run `npx markdownlint AGENTS.md` if you have the tool available locally.
- When verifying agent briefs, use shell inspection commands (`cat`, `rg`) from the repository root to confirm headings and examples render as expected.

## Coding Style & Naming Conventions
- Keep agent documents in Markdown with 80–100 character line wrapping for readability and ASCII characters unless an existing file requires otherwise.
- Follow the established structure: YAML front matter, followed by bolded section headers and lists that describe responsibilities, workflows, and examples.
- File names follow `omniveo-<area>-specialist.md`; mirror that pattern for any new agents to maintain discoverability.

## Testing Guidelines
- There is no automated test suite. Perform manual reviews to ensure Markdown renders cleanly and example dialogues remain consistent with the agent’s scope.
- Before submitting, skim for broken code fences, malformed HTML tags (e.g., `<example>` blocks), and outdated repository paths.

## Commit & Pull Request Guidelines
- Use conventional commits (e.g., `docs: clarify electron agent scope`). Include relevant issue links in the footer when applicable.
- Pull requests should summarize the affected agents, list verification steps (manual preview or lint command), and call out any coordination needed across repositories or teams.

## Security & Configuration Tips
- Never store API keys or secrets in agent briefs. Refer to environment variables or configuration repos instead.
- Keep `.claude/settings.local.json` minimal and avoid granting unnecessary command permissions when editing guidelines.
