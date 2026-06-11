# CLAUDE.md

This file documents the repository structure, conventions, and workflows for AI assistants working in this codebase.

## Repository Status

This repository contains the digital marketing strategy and content system for **PULSO — Tu Bienestar Íntimo**, an adult toys and accessories brand based in Venezuela.

- **Owner:** franciscoleondiaz-dev
- **Remote:** github.com/franciscoleondiaz-dev/FJLD_REPO
- **Default development branch:** `main`
- **Brand Instagram:** @somospulso.ve
- **Brand website:** https://www.somospulsove.com

## Project Structure

```
pulso/
  estrategia/
    ESTRATEGIA_MAESTRA.md   # Full brand & marketing strategy
    PASO_A_PASO.md          # Step-by-step action plan (4 phases)
  contenido/
    CALENDARIO_MENSUAL.md   # Monthly content calendar (reusable template)
  reels/
    GUIONES_REELS.md        # Ready-to-record reel scripts (7 scripts)
  plantillas/
    CAPTIONS_Y_TEXTOS.md    # Caption templates, DM responses, brand phrases
  ads/                      # (future) Ad copy and targeting specs
```

## Brand Context (for AI assistants)

- **Tone:** Elegant, sensual, empowering — never vulgar
- **Audience:** Women 20-35, couples 25-40, LGBTQ+ community, adults 18+
- **Platform focus:** Instagram (@somospulso.ve)
- **Sales channel:** Instagram DM + website
- **Content pillars:** Conócete (35%) · Pulso Recomienda (25%) · Conexión (20%) · Comunidad (15%) · Venta directa (5%)
- **Key constraint:** Instagram restricts explicit adult content — always frame around wellness, empowerment, and self-care

## Working with this project

When asked to create content for PULSO:
1. Follow the brand tone guide in `estrategia/ESTRATEGIA_MAESTRA.md`
2. Use caption templates from `plantillas/CAPTIONS_Y_TEXTOS.md`
3. Follow the content calendar structure in `contenido/CALENDARIO_MENSUAL.md`
4. For new reel scripts, follow the format in `reels/GUIONES_REELS.md`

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
