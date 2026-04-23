# Install Guide — Publishing and Installing the Billionaire Mindset Skill

A step-by-step walkthrough for creating the plugin structure, uploading it to GitHub, and installing it back into Cowork.

---

## Prerequisites

- macOS (this guide uses Mac paths)
- Git installed (`git --version` should return something)
- A GitHub account ([github.com](https://github.com/signup))
- Claude desktop app installed

Optional: Claude Code CLI (for the more reliable install method).

---

## Part 1: Understanding the pieces

A **plugin** is a folder containing a manifest (`plugin.json`) and whatever resources it provides — skills, commands, agents, hooks, or MCP servers.

A **marketplace** is a Git repository that can hold one or more plugins. It has a `marketplace.json` at its root listing every plugin inside.

You already have both:

- `/Users/carlos/Work/billionaire/plugins/` is the marketplace.
- Inside it is one plugin: `billionaire-mindset` (the single skill that routes through 9 minds and runs Thompson's money-as-a-game philosophy as the always-on lens).

---

## Part 2: Create the GitHub repository

1. Go to [https://github.com/new](https://github.com/new).

2. Fill in the form:
   - **Repository name:** `billionaire-mindset-skill`
   - **Description:** "Claude skill — routes business & wealth questions through 9 billionaire minds, with Thompson's money-as-a-game philosophy as the always-on lens"
   - **Visibility:** Public is easiest. Private works too, but Cowork will need to authenticate.
   - **Do NOT** check "Add a README" or "Add .gitignore" — we already have both.

3. Click **Create repository**.

4. Copy the repo URL from the next page (looks like `https://github.com/carlchanme/billionaire-mindset-skill.git`).

---

## Part 3: Push your local folder to GitHub

Open Terminal and run:

```bash
cd /Users/carlos/Work/billionaire/plugins

git init
git add .
git commit -m "Initial billionaire-mindset-skill plugin (billionaire-mindset)"
git branch -M main
git remote add origin https://github.com/<your-username>/billionaire-mindset-skill.git
git push -u origin main
```

**What each command does:**

| Command | Purpose |
|---------|---------|
| `cd` | Move into the plugins folder |
| `git init` | Turn the folder into a Git repo |
| `git add .` | Stage every file for commit |
| `git commit` | Save a snapshot with a message |
| `git branch -M main` | Rename the default branch to `main` |
| `git remote add origin` | Connect your local repo to GitHub |
| `git push -u origin main` | Upload everything |

### Authentication note

Your first `git push` will fail with a password prompt because GitHub no longer accepts plain passwords. You need one of:

**Option 1 — Personal Access Token (PAT)**

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens).
2. Click **Generate new token (classic)**.
3. Give it a name, an expiration, and check the `repo` scope.
4. Click **Generate token**, copy the token, and save it in your password manager (you can't view it again).
5. When Git prompts for a password, paste the token.

**Option 2 — SSH keys** (if you've already set up SSH with GitHub)

Change the remote URL to the SSH form:

```bash
git remote set-url origin git@github.com:<your-username>/billionaire-mindset-skill.git
```

After a successful push, refresh your GitHub repo page — you should see all the files.

---

## Part 4: Install the plugin into Cowork

### Method A — Cowork GUI

1. Open the Claude desktop app.
2. Click the **Cowork** tab.
3. In the left sidebar, click **Customize**.
4. Click the **+** button to add a plugin marketplace.
5. Paste your GitHub URL: `https://github.com/<your-username>/billionaire-mindset-skill`
6. Cowork fetches the marketplace and shows the `billionaire-mindset` plugin. Click **Install**.
7. In any Cowork chat, run `/reload-plugins` to refresh the skill registry.

### Method B — Claude Code CLI (more reliable)

If you have Claude Code CLI installed:

```bash
claude plugin marketplace add https://github.com/<your-username>/billionaire-mindset-skill
claude plugin install billionaire-mindset@billionaire-mindset-skill
```

CLI installs persist more reliably than GUI installs for third-party GitHub marketplaces (see [issue #38429](https://github.com/anthropics/claude-code/issues/38429)). If the skill disappears from Cowork after a desktop restart, use this method.

---

## Part 5: Verify installation

1. Start a new Cowork chat.
2. Type `/` and look for `billionaire-mindset-skill:billionaire-mindset` in the skill list.
3. Or ask a business question — "how should I price my app?" — and the `billionaire-mindset` skill should auto-trigger.
4. Or ask Claude directly: "list your available skills" and confirm it's loaded.

---

## Part 6: Updating your skills later

When you edit a `SKILL.md` or a manifest:

```bash
cd /Users/carlos/Work/billionaire/plugins
git add .
git commit -m "describe what you changed"
git push
```

Then in Cowork run `/reload-plugins` in any chat. The new version is picked up.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `git push` says "permission denied" or "authentication failed" | Generate a Personal Access Token (Part 3 auth note) and use that in place of a password. |
| Cowork says "marketplace not found" | Make sure the repo is public, or authenticate Cowork with GitHub. |
| Skills don't appear after install | Run `/reload-plugins`. If still nothing, restart the desktop app. |
| Plugins disappear after restart | Use the CLI install method (Part 4, Method B). |
| `plugin.json not found` or parse error | Check that folder names match the `source` paths in `marketplace.json` exactly. |

---

## Repository structure reference

```
billionaire-mindset-skill/                    # GitHub repo root
├── .claude-plugin/
│   └── marketplace.json                  # Marketplace manifest (lists the plugin)
├── billionaire-mindset/                       # The plugin
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── skills/
│       └── billionaire-mindset/
│           └── SKILL.md
├── README.md
└── INSTALL_GUIDE.md                      # This file
```
