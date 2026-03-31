# Claude Email Manager Skill

A [Claude Code](https://claude.ai/code) skill to manage your Gmail inbox using [gws-cli](https://github.com/googleworkspace/cli). Fetches unread emails, groups them by sender, and lets you act on them using simple numbered commands.

---

## Features

- Fetches today's unread emails via Gmail API (single command, no per-email approvals)
- Groups emails by sender for easy scanning
- Numbered email list for quick actions
- Supports: mark as read, delete (trash or permanent), archive
- Pure gws-cli — no shell scripts, no stored credentials

---

## Prerequisites

This skill requires **gws-cli** installed and authenticated with Gmail.

See the full setup guide: [gws-cli-setup.md](gws-cli-setup.md)

**Quick version:**

```bash
# 1. Install gws-cli
npm install -g @googleworkspace/cli

# 2. Set up GCP project + OAuth credentials
# → Follow gws-cli-setup.md

# 3. Authenticate with Gmail scope
gws auth login --scopes "https://mail.google.com/"

# 4. Verify
gws auth status
```

---

## Installation

### Option A — npx skills (recommended)

```bash
npx skills add https://github.com/YOUR_USERNAME/claude-email-manager-skill --skill email-manager
```

This uses the [skills CLI](https://www.npmjs.com/package/skills) — an open standard installer that supports Claude Code and 40+ other AI coding agents. It handles directory placement automatically and supports both project-level and global installs.

```bash
# Install globally (available in all projects)
npx skills add https://github.com/YOUR_USERNAME/claude-email-manager-skill --skill email-manager -g

# List available skills in the repo first
npx skills add https://github.com/YOUR_USERNAME/claude-email-manager-skill --list
```

After installing, restart Claude Code (or reload the window in VS Code).

### Option B — curl (single file)

```bash
mkdir -p ~/.claude/skills/email-manager
curl -o ~/.claude/skills/email-manager/SKILL.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-email-manager-skill/main/SKILL.md
```

### Option C — git clone

```bash
git clone https://github.com/YOUR_USERNAME/claude-email-manager-skill \
  ~/.claude/skills/email-manager
```

After installing, restart Claude Code (or reload the window in VS Code).

---

## Reduce Approval Prompts (Optional)

If Claude Code prompts for approval on every `gws` command and you find it disruptive, you can pre-approve all `gws` commands by adding this to `.claude/settings.local.json` or `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Bash(gws:*)"]
  }
}
```

Skip this if the default approval flow works fine for you.

---

## Usage

Once installed, trigger the skill in Claude Code:

```
Show me my emails for today
```

The skill will first show an auth warning and ask for confirmation, then display:

```
📧 TODAY'S INBOX SUMMARY (Grouped by Sender)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

boss@company.com (2 emails)
  [#1] Q1 Budget Due Today at 5 PM
  [#2] Meeting Tomorrow at 10 AM

team@project.com (1 email)
  [#3] Sprint Review Notes Available

newsletter@news.com (2 emails)
  [#4] Weekly Tech Digest #142
  [#5] Latest AI News

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 SUMMARY
  📬 Total unread: 5 emails
  👥 Unique senders: 3
  Top sender: boss@company.com (2 emails)

💡 USAGE:
  ➤ "Show email #1" — View full content
  ➤ "Delete #4, #5" — Remove emails by number
  ➤ "Mark #1, #2 as read" — Mark specific emails
  ➤ "Delete all from newsletter@news.com" — Delete by sender
```

### Actions

| You say | What happens |
|---------|-------------|
| `Show email #1` | Fetch and display full email content |
| `Delete #3` | Move to trash (reversible) |
| `Permanently delete #3` | Delete forever (cannot undo) |
| `Mark #1 as read` | Remove UNREAD label |
| `Archive #2` | Remove from INBOX |
| `Mark #4, #5 as read` | Bulk action |
| `Delete all from sender@domain.com` | Delete by sender |

---

## How It Works

1. **Warn** — Shows auth scope warning, waits for approval
2. **Check** — Verifies `gws auth status`
3. **Fetch** — Single `--page-all` command retrieves all unread emails
4. **Group** — Groups by sender, sorted by email count
5. **Display** — Numbered list grouped by sender
6. **Act** — Executes operations on demand; full email content only fetched when explicitly requested

---

## Files

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Skill definition loaded by Claude Code |
| [README.md](README.md) | This guide |
| [gws-cli-setup.md](gws-cli-setup.md) | Full gws-cli + GCP setup instructions |

---

## Troubleshooting

**`gws: command not found`** — Install with `npm install -g @googleworkspace/cli` and ensure npm global bin is in PATH.

**`Gmail not authenticated`** — Run `gws auth login --scopes "https://mail.google.com/"`.

**Permanent delete fails** — You need the full scope. Run `gws auth logout` then `gws auth login --scopes "https://mail.google.com/"`.

**No emails returned** — Test directly:
```bash
gws gmail users messages list --params '{"userId":"me","q":"is:unread after:today"}' --format json
```

**Too many approval prompts** — Add `"Bash(gws:*)"` to your Claude Code permissions (see [Reduce Approval Prompts](#reduce-approval-prompts) above).

---

## Security

- OAuth authenticated via gws-cli — no passwords in code
- No email content stored locally
- All operations run on your machine against Google's official API
- Explicit user action required for every operation

---

## Requirements

- [Claude Code](https://claude.ai/code) (any plan)
- [gws-cli](https://github.com/googleworkspace/cli) v0.16+
- Node.js (for npm install)
- A Google Cloud project with Gmail API enabled
- Gmail account
