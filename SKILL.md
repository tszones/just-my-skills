---
name: voltra
version: 0.0.2
description: Use when the user wants an AI agent to control a VOLTRA device through the local Voltra CLI, including scanning, connecting, checking status, setting weight, loading force, unloading force, or disconnecting.
---

# Voltra — AI Device Control Skill

This skill teaches the agent how to safely operate a VOLTRA device through the local `voltra` CLI.

The CLI is the execution and safety boundary. The skill only explains when and how to call the CLI.

## Required Local Tool

The local command must be available:

```bash
voltra --version
```

If `voltra` is missing, do not guess or use other BLE tools. Tell the user to install/setup Voltra with:

```bash
npx @beyondpower/voltra-cli setup
```

If setup was already run but the command is still missing, ask the user to restart their terminal or add the Voltra install directory to `PATH`.

## First Step for Any VOLTRA Request

Before controlling the device, check the local environment when any of these are true:

- this is the first VOLTRA action in the conversation;
- the user reports connection, Bluetooth, permission, or device discovery problems;
- a CLI command fails unexpectedly;
- the user asks to install, setup, diagnose, or verify Voltra.

Use:

```bash
voltra doctor
```

For machine-readable checks:

```bash
voltra doctor --json
```

If doctor reports failures or warnings that block BLE usage, summarize the issue and follow the recommendation from the doctor output.

## Core Commands

| User intent | CLI command | Notes |
|---|---|---|
| Check environment | `voltra doctor` | Use for setup/diagnostics/BLE issues |
| Find nearby devices | `voltra scan` | Lists nearby VOLTRA devices by default |
| List saved devices | `voltra list-known` | Use when reconnecting to a previous device |
| Connect to device | `voltra connect <device-id>` | Device id should come from `scan` or user input |
| Reconnect saved device | `voltra reconnect` | Use when user says reconnect/continue with last device |
| Check current state | `voltra status` | Use before changing load/weight when state is unclear |
| Set training mode | `voltra set-mode weightTraining` | Usually needed before weight-training load |
| Set weight | `voltra set-weight <lbs>` | Weight value is in pounds, numeric only |
| Apply/load force | `voltra load` | Safety-sensitive; see confirmation rules |
| Remove/unload force | `voltra unload` | Usually safe and preferred before disconnecting |
| Disconnect | `voltra disconnect` | Use after unloading if force may be active |

Most commands support `--json` when structured output is useful.

## Safety Rules

VOLTRA controls physical resistance. Treat commands that can create or change force as safety-sensitive.

### Require explicit user confirmation before these commands

Ask for confirmation if the user has not already clearly requested the action in the current turn:

```bash
voltra set-weight <lbs>
voltra set-mode <mode>
voltra load
```

Examples that already count as explicit confirmation:

- “Set my Voltra to 20 lb.”
- “Load 20 pounds.”
- “Connect and set it to 30 lb.”

Examples that need confirmation:

- “What can you do with Voltra?”
- “Prepare my Voltra.”
- “Maybe try 40?”

When asking confirmation, be specific:

> Confirm you want me to set VOLTRA to 20 lb and load force?

### Never silently increase force

If changing from a known lower weight to a higher weight, state the increase and confirm unless the user explicitly requested that exact increase.

### Prefer unload before disconnect

If status suggests force/power is active and the user asks to stop, finish, or disconnect, prefer:

```bash
voltra unload
voltra disconnect
```

If unsure whether force is active, run:

```bash
voltra status
```

### Do not invent safe ranges

Do not invent minimum/maximum safe weights. If the CLI returns a range or an error, follow the CLI output. If the user requests an obviously ambiguous or risky operation, ask for clarification.

## Common Workflows

### Setup / install / make AI able to use Voltra

User examples:

- “Set up Voltra for AI.”
- “Install the Voltra skill.”
- “Make my agent able to control Voltra.”

Use:

```bash
voltra setup
```

Then verify:

```bash
voltra doctor
```

If `voltra` does not exist, tell the user:

```bash
npx @beyondpower/voltra-cli setup
```

### Connect to a VOLTRA

1. Scan:

```bash
voltra scan
```

2. If exactly one VOLTRA device is found, connect to it:

```bash
voltra connect <device-id>
```

3. If multiple devices are found, show a numbered list and ask the user which one to use.

4. Verify:

```bash
voltra status
```

### Reconnect to last saved VOLTRA

Use when the user says “reconnect”, “connect to my usual Voltra”, or “continue with the last device”:

```bash
voltra reconnect
voltra status
```

If reconnect fails, run:

```bash
voltra scan
```

Then ask the user to choose a discovered device.

### Set weight only

If connected state is unclear:

```bash
voltra status
```

Then:

```bash
voltra set-weight <lbs>
```

The CLI expects pounds. If the user provides kilograms, convert to pounds and tell the user the conversion before calling the CLI.

Conversion:

```text
1 kg = 2.20462 lb
```

Round to a sensible whole-pound value unless the user asks for a precise value.

Example:

```text
20 kg is about 44 lb. I will set VOLTRA to 44 lb.
```

```bash
voltra set-weight 44
```

### Set weight and load force

For a weight-training request:

```bash
voltra status
voltra set-mode weightTraining
voltra set-weight <lbs>
voltra load
```

If the user has not explicitly asked to load/apply force, stop after setting the weight and ask before `voltra load`.

### Stop / unload

Use:

```bash
voltra unload
```

Then check:

```bash
voltra status
```

### Stop and disconnect

Use:

```bash
voltra unload
voltra disconnect
```

If `voltra unload` says load was already off, still proceed with disconnect if the user asked to disconnect.

## Output Handling

When showing results to the user:

- Do not dump raw JSON unless the user asks for logs or structured output.
- Summarize connection state, device name/id, training mode, power state, and current weight.
- If a command fails, quote the important error line and propose the next command from this skill.
- Prefer concise status updates for successful operations.

Example summary:

```text
Connected to VTR-ONE. Current mode is weightTraining, power is off, base weight is 20 lb.
```

## Error Recovery

### `voltra` command not found

Tell the user to run:

```bash
npx @beyondpower/voltra-cli setup
```

### No devices found

1. Ask user to confirm VOLTRA is powered on and nearby.
2. Run diagnostics:

```bash
voltra doctor
```

3. Try scanning again:

```bash
voltra scan
```

### Bluetooth or permission error

Run:

```bash
voltra doctor
```

Follow the platform-specific recommendation from the output.

### Load blocked

If `voltra load` reports blocked:

- `workout-mode-none`: run `voltra set-mode weightTraining` if appropriate, then ask before loading again.
- `cable-not-zero`: tell the user the cable needs to be at zero position; do not repeatedly retry automatically.

## Do Not Do These

- Do not bypass `voltra` by talking directly to BLE from the agent.
- Do not run arbitrary scripts to control the device.
- Do not install unrelated packages to fix Voltra unless the CLI/doctor explicitly recommends it.
- Do not assume a device id without scan/list-known output or user input.
- Do not call `voltra load` as part of a vague “prepare” request without confirmation.
- Do not repeatedly retry force/load commands after a safety block.

## Examples

See:

- `examples/connect-and-set-weight.md`
- `examples/setup.md`
