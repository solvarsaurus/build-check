# Security

## Report a problem

If you find a security problem in build-check, for example an instruction that makes the agent
send data somewhere, run a command without asking, or change files, report it privately:

- use GitHub's private vulnerability reporting: the **Security** tab of this repository, then
  **Report a vulnerability**;
- do not open a public issue for a security problem.

Say what you did, what happened and what you expected. You get a first answer within 7 days.

## What the plugin does

build-check is instructions only (Markdown files and one icon). It has no program code that runs.
It reads the files of the project you open, and it never reads chat history. It runs your tests
only after it names the command and you say yes.
