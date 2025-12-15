# Instructa AI - MCP Prompts API

This repository contains a Model Context Protocol (MCP) implementation for managing and serving AI prompts. The project is built using TypeScript and follows a monorepo structure using pnpm workspaces.

## 🚀 Features

- MCP (Model Context Protocol) implementation
- TypeScript-based architecture
- Monorepo structure using pnpm workspaces
- Environment-based configuration

## 📋 Prerequisites

- Node.js (LTS version recommended)
- pnpm (Package manager)

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/instructa-ai.git
cd instructa-ai
```

2. Install dependencies:
```bash
pnpm install
```

3. Set up environment variables:
```bash
cp packages/mcp/.env.dist packages/mcp/.env
# Edit .env file with your configuration
```

## 🏃‍♂️ Development

To start the development server:

```bash
# Start MCP development server
pnpm dev:mcp

# Build MCP package
pnpm build:mcp

# Start MCP production server
pnpm start:mcp
```

## 🏗️ Project Structure

```
.
├── packages/
│   └── mcp/          # MCP implementation package
│       ├── src/      # Source code
│       └── .env      # Environment configuration
├── package.json      # Root package.json
└── pnpm-workspace.yaml
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 🌐 Social

- X/Twitter: [@kregenrek](https://x.com/kregenrek)
- Bluesky: [@kevinkern.dev](https://bsky.app/profile/kevinkern.dev)

## 🔒 Security & Infrastructure Review

### Findings Summary

**Critical Issues**: 1  
**High Priority**: 3  
**Medium Priority**: 3

#### Critical
- **Unsafe npx usage**: Scripts use `npx --yes` which auto-installs packages without verification

#### High Priority
- **Outdated dependencies**: TypeScript 4.9.5 (current: 5.x), missing security updates
- **Missing base image pinning**: Dockerfile uses floating tag without digest
- **Incomplete .gitignore**: Missing IDE, OS, and build artifact patterns

#### Medium Priority
- **No Node.js version enforcement**: Missing engines field in package.json
- **Missing dev container features**: No Node.js version specified in devcontainer
- **Incomplete package metadata**: Empty description, author, and repository fields

### Validation Steps

```bash
# Check for outdated dependencies
pnpm outdated

# Security audit
pnpm audit --audit-level=moderate

# Validate dev container
gitpod environment devcontainer validate

# Check for secrets in git history
git log --all --full-history --source -- '*/.env*'
```

### Cost Optimization
- Add apt cleanup in Dockerfile to reduce image size (~50MB savings)
- Use multi-stage builds if adding build tools
- Consider using alpine-based images for production

## 📝 License

[MIT License](https://github.com/instructa/ai-prompts/blob/main/LICENSE)

This repository is open-source under the MIT license. You're free to use, modify, and distribute it under those terms. Enjoy building!
