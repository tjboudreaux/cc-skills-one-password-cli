# 1Password CLI Skill for Factory / Claude Code

A comprehensive skill for working with the 1Password CLI (`op` command) - covering secrets management, vault operations, environment injection, shell plugins, service accounts, and CI/CD integration.

## What This Skill Does

This skill provides expert guidance for:

- **Secrets Management**: Reading, creating, editing, and organizing secrets in vaults
- **Authentication**: Desktop app integration, service accounts, manual sign-in workflows
- **Environment Injection**: Using `op run` and `op inject` to securely pass secrets to applications
- **Shell Plugins**: Authenticating third-party CLIs (AWS, GitHub, Docker, etc.) through 1Password
- **Service Accounts**: Creating and managing automated access for CI/CD pipelines
- **CI/CD Integration**: GitHub Actions, GitLab CI, Docker, and container workflows
- **Security Best Practices**: Proper secrets hygiene and access patterns

## Coverage vs Reference Skill

This skill is a 10x improvement over the [reference skill](https://github.com/research-developer/1password-cli-skill):

| Feature | Reference | This Skill |
|---------|-----------|------------|
| Basic read/write | ✓ | ✓ |
| Environment injection | ✓ | ✓ |
| Service accounts | Basic | Full (create, permissions, expiry) |
| Shell plugins | ✗ | ✓ (50+ plugins) |
| Vault management | ✗ | ✓ (CRUD, permissions) |
| Document operations | ✗ | ✓ |
| Item sharing | ✗ | ✓ |
| CI/CD examples | Basic | GitHub Actions, GitLab, Docker |
| Category templates | ✗ | ✓ |
| Troubleshooting | Basic | Comprehensive |
| Decision tree | ✗ | ✓ |
| Quick reference | ✗ | ✓ |

## Installation

### Factory CLI (Recommended)

```bash
# Install as project skill
cp -r .factory/skills/tools-1password-cli ~/.factory/skills/

# Or keep as project skill
# Already in .factory/skills/tools-1password-cli
```

### Manual Installation for Claude Code

```bash
mkdir -p ~/.claude/skills/1password-cli
curl -o ~/.claude/skills/1password-cli/SKILL.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/cc-skills-one-password-cli/main/.factory/skills/tools-1password-cli/skill.md
```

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

The full skill documentation is in [`.factory/skills/tools-1password-cli/skill.md`](.factory/skills/tools-1password-cli/skill.md).

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## Links

- [1Password CLI Documentation](https://developer.1password.com/docs/cli)
- [1Password Service Accounts](https://developer.1password.com/docs/service-accounts)
- [Shell Plugins Guide](https://developer.1password.com/docs/cli/shell-plugins)
