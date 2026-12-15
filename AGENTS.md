# AGENTS.md — google-docs-mcp

Thin override. Canonical fleet standards: `D:\Dev\repos\mcp-central-docs\standards\AGENTS.md`.

## Repo-specific notes

- No local database — Google Docs/Drive are the source of truth. Do not add SQLite/LanceDB
  here without updating `docs/ARCHITECTURE.md`'s "no HTTP-daemon+proxy" rationale.
- OAuth token cache: `data/token.json` (gitignored). Never commit it, never log its contents.
- Ports: backend `11972`, frontend `11973` — registered in
  `mcp-central-docs/operations/WEBAPP_PORTS.md`.
- Backend framework: Starlette (no Pydantic in the REST layer) per
  `STARLETTE_NO_PYDANTIC_STANDARD.md` — this repo's REST surface is small (webapp glue only).


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
