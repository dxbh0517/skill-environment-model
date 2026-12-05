# skill-environment-model

Local, preview, staging, production: each with its own data, and nothing reaching prod by accident.

Part of [dxbh-skills](https://github.com/dxbh0517/dxbh-skills). Browse all skills at
[skills.dxbh.dev](https://skills.dxbh.dev).

## What it does

Design or repair how a project separates its environments (local, preview, staging, production) so nothing outside production can read or write production data. Maps which database, cache, queue, storage, email, payment and auth settings each environment really uses, then isolates them per provider (database branching, separate instances, key prefixes, sandbox keys) with a preview-data policy (schema-only, anonymised or protected copy) and cleanup of preview resources.

Goal: every environment has its own data and its own credentials, and the only thing that can touch production data is production code that was deployed through the release path.

## Install

```sh
# 1. skills CLI
npx skills add dxbh0517/skill-environment-model

# 2. hub installer
git clone https://github.com/dxbh0517/dxbh-skills && ./dxbh-skills/install.sh environment-model

# 3./4. manual: clone and symlink into your harness's skills folder
git clone https://github.com/dxbh0517/skill-environment-model
ln -s "$PWD/skill-environment-model/skills/environment-model" ~/.claude/skills/environment-model   # Claude Code
# or ~/.agents/skills/environment-model, ~/.cursor/skills/environment-model, ~/.codex/skills/environment-model
```

## Triggers

Use when the user says "previews use the production database", "set up a database per PR", "separate dev and prod Redis", "do I need staging", "my local env points at prod", "anonymise data for dev", "preview branches are costing money", or asks how environments should be laid out.

Not for a full multi-project hosting inventory (infra-audit), secret rotation or env validation (secrets-hygiene), or deploy and rollback mechanics (release-flow).

Works alongside [infra-audit](https://skills.dxbh.dev/skills/infra-audit), [secrets-hygiene](https://skills.dxbh.dev/skills/secrets-hygiene), [release-flow](https://skills.dxbh.dev/skills/release-flow), [project-bootstrap](https://skills.dxbh.dev/skills/project-bootstrap) if installed; it does not need them.

## Requirements

- `git`
- `sh`
- Harnesses: Claude Code, Codex, Cursor, T3 Code.

## Privacy

`scripts/detect-stack.sh` reads the repo's manifests and `.env*` files to tell which provider each database or cache URL points at. It prints the provider and host class only, never usernames, passwords or tokens. Nothing is sent over the network.

## Development

```sh
python3 tools/check_skill.py
bash tests/run.sh
```

## License

MIT
