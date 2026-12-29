# Ubuntu Pay development base image

Reusable development image for Dev Containers and Node.js projects.

## Included tools

- Node.js 22
- pnpm 10.6.5
- Git and GitHub CLI
- Infisical CLI
- Cloudflare Wrangler
- zsh with Oh My Zsh
- Cloud theme, Powerline fonts, autosuggestions, and syntax highlighting
- GitHub Copilot CLI

## Build locally

```bash
docker build -t omoi/dev-setup:node22-zsh .
```

## Use in a Dev Container

```json
{
  "image": "omoi/dev-setup:node22-zsh",
  "remoteUser": "node"
}
```

The image is published automatically by `.github/workflows/publish-dev-setup.yml` when changes under `dev-setup/` are pushed to `development`, or manually through workflow dispatch.
