# skill-manager

Personal AI CLI skill source, managed by [skillshare](https://github.com/runkids/skillshare).

## Layout

- Top-level directories = personal skills (synced to Claude + Codex)
- `_repo-name/` = tracked upstream repos (future)
- `.skillignore.local` = per-repo local filters (ignored from upstream)

## Usage

```bash
skillshare status          # overview
skillshare sync            # distribute to targets
skillshare update --all    # pull tracked repo updates
```

## Targets

- `~/.claude/skills` (Claude Code)
- `~/.codex/skills` (Codex CLI)
