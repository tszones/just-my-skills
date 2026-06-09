# Connect and Set Weight Example

User:

```text
帮我连接 Voltra，然后设置成 20kg。
```

Agent workflow:

1. If this is the first Voltra action in the conversation, run diagnostics:

```bash
voltra doctor
```

2. Find devices:

```bash
voltra scan
```

3. If exactly one VOLTRA is found:

```bash
voltra connect <device-id>
```

If multiple devices are found, ask the user which one to use.

4. Convert kg to pounds because `voltra set-weight` expects pounds:

```text
20 kg × 2.20462 = 44.0924 lb
```

Use a sensible rounded value:

```bash
voltra set-weight 44
```

5. Do not run `voltra load` unless the user explicitly asked to load/apply force.

Good final response:

```text
已连接到你的 Voltra，并把重量设置为约 44 lb（20 kg）。我还没有上力；如果你要开始加载，请确认后我再执行。
```

If the user says:

```text
确认，上力。
```

Then run:

```bash
voltra set-mode weightTraining
voltra load
```

If `voltra load` is blocked, follow the CLI message. Do not repeatedly retry automatically.
