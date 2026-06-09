# Voltra Skills

AI-agent skill for safely operating a VOLTRA device through the local Voltra CLI.

## Ordinary user install

Use the Voltra CLI setup command:

```bash
npx @beyondpower/voltra-cli setup
```

The setup command installs/updates this GitHub-hosted skill internally and runs local diagnostics.

## Internal install command

For development or debugging only:

```bash
npx skills add tszones/just-my-skills -g
```

Ordinary user docs should prefer the one-command Voltra setup flow above.

## Required local CLI

This skill expects the `voltra` command from `@beyondpower/voltra-cli`:

```bash
voltra --version
voltra doctor
```

## Files

- `SKILL.md` — main agent instructions.
- `manifest.json` — skill metadata and command inventory.
- `examples/` — workflow examples for setup and device control.
