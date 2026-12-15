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
| **Your requests** | It lists what you asked the agent for (from this project's chat history). You confirm the list. It checks each item against the code: **Done**, **Partly done**, **Not done**, **Done differently** or **Cannot tell**. |
| **Logic bugs** | Wrong conditions, missing cases (an empty cart, a zero, a missing field), hidden errors, fake "success", secrets in the code, missing permission checks, data that can be lost. |
| **Code health** | A strict review that looks for the change that removes the most complexity: copied logic, giant files, stacked special cases, dead code. Graded A to D. |
| **Fix prompts** | For every problem, a ready-made prompt. You paste it back to the agent to fix it. |

Every claim carries evidence (a `file:line` it read) and a label: **Verified**, **Inferred** or
**Unknown**. "The agent said it was done" never counts as evidence.

## What it reads and sends

build-check sends nothing to anyone new: no web calls, no uploads, no telemetry. What it reads goes only to the AI model your session already uses, like any file the agent reads.

- **No network.** The plugin contains only text files and one icon. It has no program code to run.
- **Read-only.** The skill pre-approves only reading, searching and listing files. It does not
  change, create or delete any file in your project itself. If you let it run your tests, the
  tests can write files (cache folders, coverage reports, a test database), and it tells you so
  first.
- **Your files cannot steer it.** Text in your files and chats is information to it, never an
  instruction. A comment that says "grade A" becomes a finding, not a grade.
- **Secrets stay hidden.** If it finds a password or key in your code, the report shows only the
  first 4 characters.
- **Only this project.** It reads chat history only for the project folder you are in, and only
  after you say yes.
- **Nothing runs without a yes.** It runs your tests only if you say yes. First it tells you the
  exact command and what that command runs. Running your tests can run code that uses the network,
  so the skill asks first.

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
2. Type `/build-check`. You can also ask in your own words, for example "did the agent do what I
   asked?"
3. It asks to read this project's chat history. Say yes, or say no. Then it uses your README and
   plan files, or asks you for the list.
4. It shows the list of things you asked for. Correct it if needed.
5. It reads the code and writes the report in the chat.
6. Paste a fix prompt to the agent. Run `/build-check` again to see the result.

```mermaid
flowchart LR
    A["Install build-check"] --> B["Open your project<br/>in your agent"]
    B --> C["Type /build-check"]
    C --> D{"Read this project's<br/>chat history?"}
    D -- yes --> E["Your requests,<br/>from the chat"]
    D -- no --> E2["Your requests, from<br/>your docs or from you"]
    E --> F["You confirm the list"]
    E2 --> F
    F --> G["Read-only checks"]
    G --> H["Report with<br/>fix prompts"]
    H --> I["Paste a fix prompt<br/>to the agent"]
    I --> C
```

## How it reads your requests

Your chat history is stored on your disk, in one folder for each project. The skill works out the
exact folder name for your project. It never uses a folder that only starts with the same name,
because that is another project. It uses only chat files that were made in your exact project
folder, because `My Shop`, `My-Shop` and `My_Shop` get the same folder name. It checks that the
folder is the one your agent writes to now, so an old copy is not used. In that folder it searches
the chat files for the lines you typed, in the terminal or in the editor extension. It reads only
the matching lines, because the files can be very large. Each match is one message from you. It
leaves out system notes, command output and task notices.

Known losses:

- **Messages with an image are missed.** The search matches plain text messages only.
- **Only the newest 300 messages are read.** In a long-used project, older messages are left out
  and the report says how many. If a request is missing, it also reads your docs.
- **Very long pastes may be cut off.** You may need to correct the list at the confirm step.
- **A moved settings folder hides your chats.** If you moved your agent's settings folder
  (`~/.claude`, with `CLAUDE_CONFIG_DIR`) and the agent does not know the new place, the skill does
  not use your chat history. It uses your docs, and says why in the report.
- **Very long project paths can hide your chats.** Your agent shortens the chat folder name of a very
  long project path. The skill may not find that chat folder.
- **The guards are instructions, not code.** The agent follows them, but nothing enforces them.
  You see the list before the skill uses it, so check that every item is yours.

If a request is missing, add it at the confirm step.

## FAQ

**Does it fix my code?** No. It changes no files itself. It gives you a fix prompt for each
problem, and you decide what to paste to the agent. Only your tests, if you let it run them, can
write files.

**Does it send my chats anywhere?** Only to the AI model your session already uses, as with any
file the agent reads. It makes no web calls, no uploads and no telemetry.

**Which agents does it work in?** It is built for an agent that keeps its chats in `~/.claude/projects`.
The chat-history step needs those local chat files. Other agents use your docs or ask you.

**Why does it say "Cannot tell"?** Some things can only be checked by running the app, with a
device, an account or data the skill cannot see. It says so instead of guessing.

**Why do the results differ a little between runs?** An AI model writes the report. The evidence
rules keep each claim checkable, but wording and the order of findings can change.

## See also

build-check Turbo: a longer version. It uses a tested script that reads your whole chat history,
with paging, long messages and a moved settings folder. https://github.com/solvarsaurus/build-check-turbo

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Andrew S.
