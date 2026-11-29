# Claude

Create agents that run Claude on your computer and answer you in Buzz. Each agent works in its own **Workspace** folder and can run commands and edit files on its own.

## Getting started

**Windows**

1. [Install Claude Code for Windows](https://code.claude.com/docs/en/setup)
   (2.1.169 or newer). In a fresh PowerShell window, check that
   `Get-Command claude.exe` finds it.
2. Run `claude auth login` and choose your Claude account with a subscription
   that includes Claude Code. Run `claude auth status` to confirm. No Claude
   API key is needed for subscription sign-in.
3. Fully quit and reopen Buzz after installing. Under **Settings → Agent setup
   → Harness defaults → Claude**, confirm Claude is signed in. Create a
   **Claude** agent from **Agents → New agent**.

Use the same Buzz identity and community on your phone or another computer.
Open the same ongoing chat or thread and mention the existing agent to continue
the same session. Leave Buzz running and the Windows PC awake and online. The
agent and its Claude sign-in stay on that PC. Protected Claude, Claude security
reviews, and the local transcript and usage views are unavailable on Windows.

**macOS and Linux**

1. Go to **Settings** → **Agent setup** → **Harness defaults** → **Claude** to install Claude and sign in.
2. Choose **New agent** → **Create a new agent**, and pick **Claude** as the **Harness**.
3. Mention your agent in a conversation to give it work.
4. If Claude reviews protected agents' actions, run `claude setup-token` in Terminal and paste its token under **Sign in for reviews** in Claude's **Edit configuration**. Reviews need a Claude subscription; the token lasts a year.
