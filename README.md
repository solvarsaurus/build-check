<p align="center"><img src=".claude-plugin/icon.jpg" alt="build-check" width="160"></p>

<p align="center"><b>Did your AI agent build what you asked? build-check shows the receipts.</b></p>

build-check is a skill for your AI coding agent. It is for people who build software with AI but do not
read code. You type `/build-check` in your project. You get a plain-language report that answers
three questions, with proof for every answer:

1. **Did it build what I asked?**
2. **Is the logic right?**
3. **Is the code healthy, or will the next change break something?**

## What it does

| Check | What you get |
|-------|--------------|
| **Your requests** | It lists what you asked the agent for, from your project documents (README, spec, plan, todo files) or from you. You confirm the list. It checks each item against the code: **Done**, **Partly done**, **Not done**, **Done differently** or **Cannot tell**. |
| **Logic bugs** | Wrong conditions, missing cases (an empty cart, a zero, a missing field), hidden errors, fake "success", secrets in the code, missing permission checks, data that can be lost. |
| **Code health** | A strict review that looks for the change that removes the most complexity: copied logic, giant files, stacked special cases, dead code. Graded A to D. |
| **Fix prompts** | For every problem, a ready-made prompt. You paste it back to the agent to fix it. |

Every claim carries evidence (a `file:line` it read) and a label: **Verified**, **Inferred** or
**Unknown**. "The agent said it was done" never counts as evidence.

## What it reads and sends

build-check sends nothing anywhere: no web calls, no uploads, no telemetry. What it reads goes only to the AI model your session already uses, like any file the agent reads.

- **Only your project's files.** It reads the code and documents in the project folder you open.
  It never reads your chat history, conversation logs or the agent's memory.
- **No network.** The plugin contains only text files and one icon. It has no program code to run.
- **Read-only.** The skill pre-approves only reading, searching and listing files. It does not
  change, create or delete any file in your project itself. If you let it run your tests, the
  tests can write files (cache folders, coverage reports, a test database), and it tells you so
  first.
- **Your files cannot steer it.** Text in your files is information to it, never an instruction.
  A comment that says "grade A" becomes a finding, not a grade.
- **Secrets stay hidden.** If it finds a password or key in your code, the report shows only the
  first 4 characters.
- **Nothing runs without a yes.** It runs your tests only if you say yes. First it tells you the
  exact command and what that command runs.

An honest limit: a skill tells the agent what to do and what not to do. It is not a sandbox. The
safety comes from these instructions. Usually your agent also asks you before it uses a tool the
skill did not pre-approve (the skill pre-approves only reading files). In auto or bypass mode your
agent does not ask, so the instructions are the only guard.

## Install

In your agent (version 2.1.275 or later), type:

```
/plugin install build-check --marketplace solvarsaurus/build-check
```

On older versions, use two steps:

```
/plugin marketplace add solvarsaurus/build-check
/plugin install build-check@build-check
```

## Use

1. Open your project folder in your agent.
2. Type `/build-check`, or ask in your own words (see the examples below).
3. It lists what you asked for, from your project documents. If it finds none, it asks you.
   Correct the list if needed.
4. It reads the code and writes the report in the conversation.
5. Paste a fix prompt to the agent. Run `/build-check` again to see the result.

```mermaid
flowchart LR
    A["Install build-check"] --> B["Open your project<br/>in your agent"]
    B --> C["Type /build-check"]
    C --> E["Your requests, from<br/>your docs or from you"]
    E --> F["You confirm the list"]
    F --> G["Read-only checks"]
    G --> H["Report with<br/>fix prompts"]
    H --> I["Paste a fix prompt<br/>to the agent"]
    I --> C
```

## Examples

| You type | What you get |
|----------|--------------|
| `/build-check` | The full check: your requests from your docs, then bugs, code health and fix prompts. |
| `Did the agent build what I asked? Here is my list: a login page, 10% off for members, an email receipt.` | Each item on your list checked against the code, with a `file:line` for each verdict. |
| `Check my app against the requests in docs/plan.md` | The requests read from that plan file, checked one by one. |
| `Did the AI do what I asked? You may run my tests.` | The same check, and it also runs your tests after it names the command. |

## Try it on the demo project

The folder `examples/bakery-shop` is a small sample project with known problems. Open that folder
in your agent and type `/build-check`. The report should show:

- request 3 (10% off for members) **Done differently**: the code gives a different discount;
- request 4 (email receipt) **Not done**: nothing sends a receipt;
- a bug in `app/checkout.py`: an empty cart breaks checkout;
- a code-health finding: the price total is worked out in more than one place.

## Troubleshooting

| Problem | What to do |
|---------|------------|
| `/build-check` is not found | Run `/plugin` and check that build-check is installed and enabled. Then start a new session. |
| It asks you for the list | Your project has no README, spec, plan or todo file with requests. Type the list, one item per line, or add a plan file. |
| A request is missing or wrong | Correct the list at the confirm step, before it checks anything. |
| "Cannot tell" on an item | That item needs the running app, a device, an account or data the skill cannot see. Check it by hand, or let it run your tests. |
| It asks before running tests | That is by design. Say yes or no. |
| Results differ a little between runs | An AI model writes the report. The evidence rules keep each claim checkable, but wording and order can change. |

## FAQ

**Does it fix my code?** No. It changes no files itself. It gives you a fix prompt for each
problem, and you decide what to paste to the agent. Only your tests, if you let it run them, can
write files.

**Does it read my chats?** No. It reads only the files in your project folder.

**Which agents does it work in?** Any agent that can load this skill and read files.

## Support

- Questions and bugs: open an issue at https://github.com/solvarsaurus/build-check/issues
- Security problems: see [SECURITY.md](SECURITY.md). Do not report them in a public issue.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Andrew S.
