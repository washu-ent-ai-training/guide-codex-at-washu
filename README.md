<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Codex at WashU</h1>

<p align="center">
  <b>A practical guide for developers, research software engineers, and researchers who code</b><br>
  WashU IT Enterprise AI
</p>

> [!WARNING]
> **DRAFT.** This guide is still being reviewed and may change. It summarizes good practice and doesn't replace
> WashU policy or your agreements. For current access, cost, and approvals, see
> [OpenAI at WashU](https://it.washu.edu/openai) and **[ai.wustl.edu](https://ai.wustl.edu/)**. If anything here
> conflicts with policy, policy wins.

> [!IMPORTANT]
> **Personal accounts aren't covered, even with a @wustl.edu email.** An account you sign up for yourself isn't
> protected by any WashU agreement. Use only the **WashU-managed workspace** you reach through WashU sign-in, and
> remember that only specific tools and APIs are approved for PHI. Check **[ai.wustl.edu](https://ai.wustl.edu/)**.

---

## In one minute

[Codex](https://learn.chatgpt.com/docs/codex/cli) is OpenAI's coding agent. It reads your files, runs commands, and
writes code in your terminal, your editor, or in the cloud. At WashU it comes with **ChatGPT Edu**.

- **Codex is not approved for PHI or FERPA-protected data.** It has its own rules, separate from ChatGPT Edu chat.
  See [ai.wustl.edu](https://ai.wustl.edu/) for current approvals.
- **Sign in to the WashU ChatGPT Edu workspace** through WashU sign-in, and only after you've been granted Codex access. A personal ChatGPT account isn't covered by WashU's agreements, even if it uses your @wustl.edu email.
- **Your working folder is your data boundary**, and **you're accountable for the code** it writes.

## Getting access

| Step | What to do |
|---|---|
| 1 | Have a **ChatGPT Edu** license (faculty and staff). See [OpenAI at WashU](https://it.washu.edu/openai). |
| 2 | **WashU Medicine:** submit a WashU Medicine AI exception request first, as described on the OpenAI at WashU page. |
| 3 | Complete the **Codex responsible use addendum**: [acceptance.wustl.edu/accept?ack=CODEX](https://acceptance.wustl.edu/accept?ack=CODEX). |
| 4 | Install Codex and sign in with ChatGPT using your WashU account (below). |

```bash
# install (pick one)
brew install --cask codex                            # macOS
npm install -g @openai/codex                         # any platform with Node.js
# Windows: see https://learn.chatgpt.com/docs/codex/cli

cd my-project
codex login            # choose "Sign in with ChatGPT" and pick the WashU ChatGPT Edu workspace
codex login status     # confirm how you're signed in
```

In the VS Code extension, open the Codex **profile menu** and confirm it shows the WashU workspace, not a personal account. If your browser is signed in to a personal ChatGPT account, sign out of it first or use a separate browser profile.

## What can go in

| ✅ Generally fine | ⛔ Keep out |
|---|---|
| Source code and documentation | **PHI** of any kind, including in datasets, logs, extracts, and screenshots |
| Research code and methods | **FERPA-protected student records**, including test data copied from real systems |
| Synthetic or properly de-identified test data | **Secrets:** `.env` files, keys, tokens, certificates |
| Public datasets | **Controlled or export-restricted** code and data, and anything your IRB protocol, data use agreement, or sponsor bars from cloud processing |

**Need AI help with PHI?** Use a tool that's approved for it. See [ai.wustl.edu](https://ai.wustl.edu/) for the
current list, and use the minimum data needed.

## Your working folder is your data boundary

Codex sends what it reads (files, command output, logs) to OpenAI to generate a response. Start it **in the project
folder, never your home directory**, and keep secrets and regulated data out of that folder.

```
my-project/
├── src/               ✓ read and edit
├── tests/fixtures/    ✓ synthetic test data only
├── AGENTS.md          ✓ instructions for Codex
├── .env               ✗ keep secrets out of the folder
└── data/              ✗ never PHI or student records
```

Codex has no ignore file for reads, so **keeping sensitive files out of the folder is the main protection.**

## Set up your guardrails

Copy [`templates/config.toml`](templates/config.toml) to `~/.codex/config.toml`. It sets:

| Setting | What it does |
|---|---|
| `sandbox_mode = "workspace-write"` + `approval_policy = "on-request"` | Codex edits and runs commands only inside your project, and asks before anything else |
| `network_access = false` | No internet from commands unless you turn it on for a project |
| `forced_login_method = "chatgpt"` | Uses your ChatGPT Edu sign-in, not an API key |
| `[shell_environment_policy]` | Stops passing shell variables named like `KEY`, `SECRET`, or `TOKEN` to commands. **By default Codex passes them**, so this matters |
| `[history] persistence = "none"` | Doesn't keep the running history file |
| `[feedback]` and `[analytics]` off | No feedback uploads or anonymous usage data |

And a few habits:

- **Review commands before you approve them.** Approval prompts are your last line of defense.
- **Avoid `--yolo`** (`--dangerously-bypass-approvals-and-sandbox`). It turns off both the sandbox and approvals. Use it only in a throwaway container with no real credentials.
- **Open repositories you didn't write in read-only mode first:** `codex --sandbox read-only`.

## Code and input you didn't write

| Review before you run or merge | Check every dependency | Treat outside input as untrusted |
|---|---|---|
| You're accountable for generated code. Read it, test it, and keep unreviewed code out of production. Use `/review` for a second look, not as a substitute for yours. | Confirm a suggested package exists, is maintained, and has a suitable license. AI tools can suggest names that don't exist, and attackers register look-alikes. | An `AGENTS.md` in a cloned repo, a web page, an issue, or tool output can carry instructions. Read instruction files you didn't write, and add only MCP servers you trust. |

## Two data habits

- **Use the minimum data needed.** Give the tool only the files, rows, and fields the task requires, especially for anything you want to protect. Smaller is safer, and usually gives better answers.
- **Delete chats, sessions, and cloud tasks when you're done.** Don't keep conversations or transcripts with sensitive context longer than you need them.

## Where your session data lives

- **On your computer.** Session transcripts are saved under `~/.codex/sessions` (and `~/.codex/archived_sessions`), including what Codex read. There's no automatic time-based cleanup, so **delete sessions when you're done** with the work. `[history] persistence = "none"` stops the separate `~/.codex/history.jsonl` file.
- **At OpenAI.** When you sign in with ChatGPT Edu, Codex follows the WashU workspace's data retention settings, and Edu data isn't used to train OpenAI's models by default.
- **Feedback can include your session.** `/feedback` can attach logs and the current session. Skip it on sensitive work (the template turns uploads off).
- **Codex cloud** runs tasks on OpenAI's servers with a copy of your repository. The same data rules apply: no PHI, no student records, and don't add secrets to cloud environments unless a task needs them.
- **Your login token** is in `~/.codex/auth.json` or your OS keychain. Treat it like a password.

## Make Codex follow your conventions

Codex reads **`AGENTS.md`** at the start of every session: your build and test commands, conventions, and rules.
Start from [`templates/AGENTS.md`](templates/AGENTS.md), or run `/init` and edit the result. Keep it short.
`AGENTS.md` is both Codex's native file and the shared standard other agents read, so the same file also works
with Claude Code (add `@AGENTS.md` to its `CLAUDE.md`) and GitHub Copilot. **We recommend it as your project's one
instruction file.** For more, see the [AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md).

## Templates in this repository

| File | What it does |
|---|---|
| [`templates/config.toml`](templates/config.toml) | Careful `~/.codex/config.toml`: sandbox, approvals, ChatGPT sign-in, secrets kept out of commands, no history file, no feedback or analytics uploads |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Starter project instructions: commands, conventions, boundaries, data rules, definition of done |

## Common questions

**Can I use Codex with patient data or student records?**
No. Codex isn't approved for PHI or FERPA-protected data. Use an approved tool, and talk to WashU IT before building
anything that processes PHI.

**ChatGPT Edu chat and Codex have different rules. Why?**
They're separate products with separate approvals. Treat Codex as its own tool with stricter rules, and check
[ai.wustl.edu](https://ai.wustl.edu/) for what each one is approved for.

**Can I use my own API key or a personal ChatGPT account?**
Not for WashU work. Use the WashU ChatGPT Edu workspace after completing the Codex addendum. A personal account isn't covered, even with your @wustl.edu email.

**How much does it cost?**
See [ai.wustl.edu](https://ai.wustl.edu/) and [OpenAI at WashU](https://it.washu.edu/openai) for current licensing and pricing.

**Does Codex learn from my corrections?**
Not between sessions. Put your conventions in `AGENTS.md`.

## Learn more

- [OpenAI at WashU](https://it.washu.edu/openai) · [AI tools at WashU](https://ai.wustl.edu/)
- [Codex documentation](https://learn.chatgpt.com/docs/codex/cli) · [Approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) · [Config reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [Codex Tips and Tricks](https://github.com/washu-ent-ai-training/guide-codex-tips) · [Claude Code at WashU](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu)

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
This guide summarizes good practice. WashU policy and your agreements govern. Not affiliated with or endorsed by OpenAI. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
