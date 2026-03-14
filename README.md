# 1Password CLI Skill

A comprehensive Agent Skills standard skill for the 1Password CLI (`op` command) — covering secrets management, vault operations, environment injection, shell plugins, service accounts, and CI/CD integration.

Works with **Claude Code**, **Factory Droid**, **OpenClaw**, and the **Vercel Labs Skills CLI** (`npx skills`).

## Quick Install

### Vercel Skills CLI (Recommended)

```bash
npx skills add tjboudreaux/cc-skills-one-password-cli
```

### Claude Code

```bash
git clone https://github.com/tjboudreaux/cc-skills-one-password-cli.git
cp -r cc-skills-one-password-cli/.claude/skills/tools-1password-cli ~/.claude/skills/
```

### Factory Droid

```bash
git clone https://github.com/tjboudreaux/cc-skills-one-password-cli.git
cp -r cc-skills-one-password-cli/.factory/skills/tools-1password-cli ~/.factory/skills/
```

### OpenClaw

```bash
git clone https://github.com/tjboudreaux/cc-skills-one-password-cli.git
cp -r cc-skills-one-password-cli/.agents/skills/tools-1password-cli ~/.agents/skills/
```

### Manual (any platform)

```bash
curl -o SKILL.md \
  https://raw.githubusercontent.com/tjboudreaux/cc-skills-one-password-cli/main/SKILL.md
```

Place the downloaded `SKILL.md` into your platform's skill discovery directory.

## What This Skill Does

This skill provides expert guidance for:

- **Secrets Management**: Reading, creating, editing, and organizing secrets in vaults
- **Authentication**: Desktop app integration, service accounts, manual sign-in workflows
- **Environment Injection**: Using `op run` and `op inject` to securely pass secrets to applications
- **Shell Plugins**: Authenticating third-party CLIs (AWS, GitHub, Docker, etc.) through 1Password
- **Service Accounts**: Creating and managing automated access for CI/CD pipelines
- **CI/CD Integration**: GitHub Actions, GitLab CI, Docker, and container workflows
- **Security Best Practices**: Proper secrets hygiene and access patterns

## Prerequisites

- [1Password CLI](https://developer.1password.com/docs/cli/get-started) installed (`brew install 1password-cli`)
- 1Password desktop app (for biometric authentication) or service account token
- Version 2.x recommended (this skill covers v2.32.0+)

## Usage Examples

### Basic Secrets Access

```bash
# Read a secret
op read "op://Private/API Keys/openai-key"

# Run command with injected secrets
export API_KEY="op://Production/Service/api-key"
op run -- ./my-script.sh
```

### Development Workflow

```bash
# Create .env with references
cat > .env.local << 'EOF'
DATABASE_URL="op://Dev/Postgres/connection-string"
API_KEY="op://Dev/Stripe/secret-key"
EOF

# Start dev server with secrets
op run --env-file=.env.local -- npm run dev
```

### CI/CD Integration

```yaml
# GitHub Actions
- name: Deploy with secrets
  env:
    OP_SERVICE_ACCOUNT_TOKEN: ${{ secrets.OP_TOKEN }}
  run: op run --env-file=.env.ci -- ./deploy.sh
```

## Skill Trigger Phrases

The skill activates when you ask about:

- "1password", "op command", "op cli"
- "secrets management", "api keys from vault"
- "op run", "op read", "op inject"
- "service account token", "environment secrets"
- "shell plugins", "authenticate cli"

## Documentation

The full skill documentation is in [`SKILL.md`](SKILL.md).

## Platform Discovery

| Platform | Discovery Path | Resolution |
|----------|---------------|------------|
| Claude Code | `.claude/skills/tools-1password-cli/SKILL.md` | Symlink → root `SKILL.md` |
| Factory Droid | `.factory/skills/tools-1password-cli/SKILL.md` | Symlink → root `SKILL.md` |
| OpenClaw | `.agents/skills/tools-1password-cli/SKILL.md` | Symlink → root `SKILL.md` |
| Vercel Skills CLI | Root `SKILL.md` | Direct |

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

**Note:** Edit only the root `SKILL.md` — all platform paths are symlinks to it.

## Links

- [1Password CLI Documentation](https://developer.1password.com/docs/cli)
- [1Password Service Accounts](https://developer.1password.com/docs/service-accounts)
- [Shell Plugins Guide](https://developer.1password.com/docs/cli/shell-plugins)
