# Voltra Setup Example

User:

```text
帮我把 Voltra 配好，让 AI 可以控制它。
```

Agent workflow:

1. Check whether the local CLI exists:

```bash
voltra --version
```

2. If the command exists, run setup:

```bash
voltra setup
```

3. Verify diagnostics:

```bash
voltra doctor
```

4. If `voltra` does not exist, tell the user to run:

```bash
npx @beyondpower/voltra-cli setup
```

5. Final response should summarize what is ready and what the user can ask next.

Example final response:

```text
Voltra CLI and Skills are ready. Bluetooth diagnostics passed. You can now ask me to connect to your Voltra or set a target weight.
```
