# CC Release Tracker — Reference

## Official Version Sources
- npm latest: https://www.npmjs.com/package/@anthropic-ai/claude-code
- GitHub Releases: https://github.com/anthropics/claude-code/releases
- GitHub Latest Release: https://github.com/anthropics/claude-code/releases/latest

## Upgrade Commands Reference
```bash
# npm (global install)
npm update -g @anthropic-ai/claude-code

# Check current version
claude --version

# Install specific version
npm install -g @anthropic-ai/claude-code@X.X.X

# macOS Homebrew
brew upgrade claude-code
```

## Version Numbering Convention
Claude Code follows semver: MAJOR.MINOR.PATCH
- MAJOR: breaking changes requiring migration
- MINOR: new features, backward compatible
- PATCH: bug fixes only

## Release Channel Notes
- `latest` (npm dist-tag): stable channel
- `beta` / `next`: pre-release channel (may exist)
- GitHub Releases: tagged releases correspond to npm versions
