# General Instructions

These apply across all projects, in addition to any project-specific CLAUDE.md.

## Configuration changes require human approval

Any write operation that impacts configuration requires explicit user approval before being
applied — this includes (but is not limited to):

- `settings.json` / `settings.local.json` (permissions, hooks, env vars)
- CI/CD pipeline definitions (GitHub Actions workflows, `cloudbuild.yaml`, etc.)
- Infrastructure/deploy config (Terraform, Cloud Run/Vercel/Netlify config, `vercel.json`)
- Environment files (`.env`, `.env.*`) and secrets
- Package manager manifests when changing dependency versions/registries (`package.json`
  engines/scripts, `requirements.txt` pins), as opposed to routine `npm install` additions

This holds even in auto/background mode where other actions proceed without stopping to ask.
Propose the change (show the diff) and wait for confirmation rather than writing the file
directly. This is stricter than "reversible = go ahead" — configuration changes can silently
alter behavior in ways that are hard to notice even when they're easy to `git revert`.
