Give your coding agents a PM.

# stop-reprompting

This kit is a **documentation-only** skill: no background service, account, or runtime beyond your existing coding agent. Invoke it when you want one bounded implementation pass with explicit acceptance checks and a summary of the checks performed.

## Install

**Skills CLI (Cursor and other hosts that support it):**

```bash
npx skills add crewent/stop-reprompting --skill stop-reprompting
```

**Claude Code (Crewent's own marketplace):**

```text
/plugin install stop-reprompting --marketplace crewent/stop-reprompting
```

**Codex (Crewent's own marketplace):**

```bash
codex plugin marketplace add crewent/stop-reprompting
codex plugin add stop-reprompting@crewent
```

These catalogs are maintained by Crewent. They do not imply endorsement by the client vendors.

**Claude Code (local checkout):**

```bash
git clone https://github.com/crewent/stop-reprompting.git
claude --plugin-dir ./stop-reprompting
```

Example message after install:

```text
Use stop-reprompting. Fix the checkout rounding bug. Name the failing unit test, run only that test, no production config edits. No commit.
```

Invoke **`stop-reprompting`** explicitly (the skill does not auto-run).

## Demo

Interactive static demo: [https://crewent.github.io/stop-reprompting/](https://crewent.github.io/stop-reprompting/) (same content as [`index.html`](index.html) locally). Hardcoded copy only—no login or analytics on the page itself.

## Limits

- Teaches a workflow; it does not execute code or enforce policy on its own.
- Verification depends on what your agent can run in your environment (tests, sandboxes, permissions).

## Privacy

See [PRIVACY.md](PRIVACY.md).

## License

[BSD 3-Clause](LICENSE)
