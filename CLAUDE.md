# CLAUDE.md

This file documents the repository structure, conventions, and workflows for AI assistants working in this codebase.

## Repository Status

This is a **freshly initialized repository** with no source code yet. This CLAUDE.md serves as the foundational guide — update it as the project evolves.

- **Owner:** franciscoleondiaz-dev
- **Remote:** github.com/franciscoleondiaz-dev/FJLD_REPO
- **Default development branch:** `main`

---

## Git Workflow

### Branch Convention

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Docs: `docs/<short-description>`
- AI-assisted branches follow the pattern: `claude/<task-slug>`

### Commit Convention

Write commits in the imperative mood, describing *what* the commit does:
```
Add user authentication flow
Fix null pointer in payment handler
Update README with setup instructions
```

- Keep the subject line under 72 characters
- No trailing periods
- Reference issue numbers at the end when relevant: `(#42)`

### Push Policy

Always push with tracking:
```bash
git push -u origin <branch-name>
```

Never force-push to `main`. Create a PR for all changes to `main`.

---

## Development Guidelines

### Code Style

- Prefer clarity over cleverness
- No commented-out dead code — delete it
- No comments that restate what the code does — only add comments for non-obvious *why*
- No placeholder TODO comments without an associated issue

### Testing

- Write tests for all new behaviour, not just happy paths
- Tests live alongside or adjacent to the code they cover
- Run the full test suite before pushing

### Security

- Never commit secrets, API keys, tokens, or credentials
- Use environment variables for all configuration values
- `.env` files are gitignored; use `.env.example` to document required variables

---

## Available MCP Integrations

This workspace has the following MCP servers connected. Use them when relevant to tasks.

| Integration | Server ID prefix | Primary use |
|---|---|---|
| **GitHub** | `mcp__github__` | Repos, PRs, issues, CI, branches |
| **Slack** | `mcp__e775c057__` | Messaging, channels, search |
| **Google Calendar** | `mcp__b23fca63__` | Events, scheduling, availability |
| **Google Drive** | `mcp__f7e13111__` | Files, documents, sharing |
| **Gmail** | `mcp__edbc3f63__` | Email threads, drafts, labels |
| **HubSpot** | `mcp__c3c114d7__` | CRM contacts, campaigns, analytics |
| **Canva** | `mcp__ba53d576__` | Design assets, brand templates |
| **Spotify** | `mcp__36c8d055__` | Playlists, currently playing |

### GitHub Scope

MCP GitHub tools are scoped to `franciscoleondiaz-dev/FJLD_REPO` only. To access additional repositories, use `mcp__claude-code-remote__list_repos` to check availability.

---

## Claude Code on the Web

This repository is used via Claude Code on the web (remote execution environment). Key notes:

- The container is **ephemeral** — any work must be committed and pushed to persist
- Always commit and push before ending a session
- The working directory is `/home/user/FJLD_REPO`
- Git is pre-configured with SSH commit signing

### Session Start Checklist

1. Check current branch: `git branch`
2. Pull latest changes: `git pull origin <branch>`
3. Verify clean state: `git status`

---

## Updating This File

Keep CLAUDE.md current as the project grows. Update it whenever:
- A new tech stack or framework is added
- A new convention is established
- A significant architectural decision is made
- New MCP integrations are added or removed
