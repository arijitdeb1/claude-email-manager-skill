---
name: email-manager
description: "Manage Gmail inbox using gws-cli. Fetch unread emails from today, group by sender, show numbered email list. Quick actions: mark read, delete, archive, trash. Execute: gws auth login --scopes 'https://mail.google.com/' first. Use: 'Show my emails' or 'Show emails from today' → get sender-grouped list → 'Delete #1' or 'Mark #2 as read'. No shell scripts, pure gws-cli commands."
compatibility: gws-cli (v0.16+), Gmail authenticated
---

## 🎯 Core Purpose

**Direct Gmail access without shell scripts. Pure gws-cli commands. Numbered email system for easy actions.**

Input: User asks for emails, actions
Output: **STRICT FORMAT** (numbered list + summary + stats)
Actions: Delete, Mark Read, Archive using email numbers

---

## ⚠️ CRITICAL: AUTHENTICATION SCOPE REQUIREMENT

**BEFORE executing any email-manager operations:**

1. **Show this warning to user first** - Get approval before proceeding
2. **Check authentication scope** - Verify user has correct scope
3. If user approves, proceed to STEP 1

If you plan to use "permanently delete" action, you MUST authenticate with the correct scope:

```bash
gws auth login --scopes "https://mail.google.com/"
```

**Why?** If you logged in previously WITHOUT this scope, "permanently delete" will fail. You must:

1. **Logout first:**
   ```bash
   gws auth logout
   ```

2. **Login with correct scope:**
   ```bash
   gws auth login --scopes "https://mail.google.com/"
   ```

3. **Verify:**
   ```bash
   gws auth status
   ```

**⚠️ Show this warning to user at start of conversation:**
```
⚠️  IMPORTANT: This skill requires Gmail authentication with proper scope.

If you've already logged in with 'gws auth' but without the scope,
the "permanently delete" feature will NOT work.

To enable full functionality (including permanent delete):

1. Run: gws auth logout
2. Run: gws auth login --scopes "https://mail.google.com/"
3. Run: gws auth status (verify authenticated)

Continue with email-manager? [Y/n]
```

---

## 📋 EXECUTION FLOW (AGENT MUST FOLLOW)

### STEP 0: SHOW WARNING & GET APPROVAL (ALWAYS FIRST)

**Display this BEFORE doing anything:**

```
⚠️  IMPORTANT: This skill requires Gmail authentication with proper scope.

If you've already logged in with 'gws auth' but without the scope,
the "permanently delete" feature will NOT work.

To enable full functionality (including permanent delete):

1. Run: gws auth logout
2. Run: gws auth login --scopes "https://mail.google.com/"
3. Run: gws auth status (verify authenticated)

Continue with email-manager? [Y/n]
```

**Wait for user approval. If user says NO, STOP here.**
**If user says YES, proceed to STEP 1.**

---

### STEP 1: Check Authentication
```bash
gws auth status
```

**If fails:**
```
⚠️  Gmail not authenticated.
Run: gws auth login --scopes "https://mail.google.com/"
```

**If passes:** Proceed to STEP 2

---

### STEP 2: Fetch Unread Emails (SINGLE COMMAND - NO INDIVIDUAL APPROVALS)

**2A. Fetch all unread emails from target date using ONE command only:**

Determine the date in YYYY/MM/DD format (e.g., `2026/03/26`)

```bash
gws gmail users messages list --params '{"userId":"me","q":"is:unread after:YYYY/MM/DD"}' --page-all
```

**This single command returns:**
- Message ID (in `id` field)
- Thread ID (in `threadId` field)
- All metadata in JSON response

**2B. Process all results from STEP 2A locally:**
- Extract all message IDs from the JSON response
- Collect sender info from response (if available)
- Group by sender
- Sort by message count

**DO NOT fetch individual email details yet** - Wait for user to ask for specific email content.

**Then proceed to STEP 3**

---

### STEP 3: Group Emails by Sender (From STEP 2A response)

**From the JSON response in STEP 2A:**
1. Extract all message IDs
2. Group IDs by threadId (emails in same thread = same sender/conversation)
3. Count emails per thread/sender

**Create summary grouping:**
- Group consecutive message IDs by conversation
- Number sequentially: [#1], [#2], etc.
- Show sender info if available in response, otherwise mark as "[Subject from thread]"
- Sort groups by message count (most first)

**Example result (54 emails from March 24):**
```
HDFC Bank UPI Alerts (12 emails)
  [#1] UPI transaction - Rs. 100
  [#2] UPI transaction - Rs. 250
  [#3] UPI transaction - Rs. 17,634
  ...

Zerodha - Investment Updates (5 emails)
  [#13] Your portfolio update
  [#14] Market insights
  ...

ByteByteGo Newsletter (3 emails)
  [#18] System Design Interview
  [#19] API Design Best Practices
  ...
```

**NO individual email fetches needed yet.**

---

### STEP 4: STRICT OUTPUT FORMAT (GROUPED BY SENDER)

**MUST follow this exactly. No variations.**

```
📧 TODAY'S INBOX SUMMARY (Grouped by Sender)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

boss@company.com (2 emails)
  [#1] Q1 Budget Due Today at 5 PM
  [#2] Meeting Tomorrow at 10 AM

support@api.com (1 email)
  [#3] Alert: API Key Expires in 7 Days

team@project.com (1 email)
  [#4] Sprint Review Notes Available

newsletter@news.com (2 emails)
  [#5] Weekly Tech Digest #142
  [#6] Latest AI News

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 SUMMARY
  📬 Total unread: 6 emails
  👥 Unique senders: 4
  Top sender: boss@company.com (2 emails)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 USAGE:
  ➤ "Show email #1" — View full content
  ➤ "Delete #5, #6" — Remove emails by number
  ➤ "Mark #1, #2 as read" — Mark specific emails
  ➤ "Delete all from newsletter@news.com" — Delete by sender
```

**Rules:**
- Group by sender email address
- Show count of emails per sender: `sender@domain.com (N emails)`
- Indent email list under sender: `  [#N] Subject`
- Number emails sequentially across all groups [#1], [#2], etc.
- Subject: First 50 chars only
- Summary shows: total count, unique senders, top sender
- No priority emoji or labels needed

---

### STEP 5: HANDLE ACTIONS (User requests action using numbers or email details)

**User says: "Delete #1"** (moves to trash, reversible)
**User says: "Permanently delete #1"** (cannot undo - use with care)
**User says: "Mark #2, #3 as read" or "Archive #4"**
**User says: "Show email #1"** (fetch full content only when asked)

**Action Mapping:**

| User says | Do this |
|-----------|---------|
| `delete #N` or `trash #N` | `gws gmail users messages trash --params '{"userId":"me","id":"MSG_ID"}'` (moves to trash, reversible) |
| `permanently delete #N` | `gws gmail users messages delete --params '{"userId":"me","id":"MSG_ID"}'` (permanent, cannot undo) |
| `mark #N as read` | `gws gmail users messages modify --params '{"userId":"me","id":"MSG_ID"}' --json '{"removeLabelIds":["UNREAD"]}'` |
| `archive #N` | `gws gmail users messages modify --params '{"userId":"me","id":"MSG_ID"}' --json '{"removeLabelIds":["INBOX"]}'` |
| `show email #N` | Only then fetch: `gws gmail users messages get --params '{"userId":"me","id":"MSG_ID"}'` |

**Show confirmation:**
```
✅ Deleted email #1
✅ Marked #2, #3 as read (2 total)
✅ Archived #4
```

**KEY RULE: Only fetch individual email details when user explicitly asks "show email #N"**
**Do NOT fetch all emails upfront - that causes 50+ approval requests.**

---

## 🔧 All gws-cli Commands (Reference)

### Check Auth Status
```bash
gws auth status
```

### If Not Authenticated
```bash
# Use full scope URL for better compatibility
gws auth login --scopes "https://mail.google.com/"

# Or simpler form (both work):
gws auth login --scopes gmail
```

### Fetch Unread from Today
```bash
# IMPORTANT: Replace YYYY/MM/DD with today's date in system timezone
# Example: if today is March 26, 2026: 2026/03/26
gws gmail users messages list --params '{"userId":"me","q":"is:unread after:YYYY/MM/DD"}' --page-all
```

### Get Full Email
```bash
gws gmail users messages get --params '{"userId":"me","id":"MESSAGE_ID"}' --format json
```

### Mark as Read (Remove UNREAD label)
```bash
gws gmail users messages modify --params '{"userId":"me","id":"MESSAGE_ID"}' --json '{"removeLabelIds":["UNREAD"]}'
```

### Delete Permanently
```bash
# Permanent delete
gws gmail users messages delete --params '{"userId":"me","id":"MESSAGE_ID"}'

# Or move to trash (safer, reversible):
gws gmail users messages trash --params '{"userId":"me","id":"MESSAGE_ID"}'
```

### Archive (Remove from INBOX)
```bash
gws gmail users messages modify --params '{"userId":"me","id":"MESSAGE_ID"}' --json '{"removeLabelIds":["INBOX"]}'
```

### Add Label
```bash
gws gmail users messages modify --params '{"userId":"me","id":"MESSAGE_ID"}' --json '{"addLabelIds":["LABEL_ID"]}'
```

### Get Available Labels
```bash
gws gmail users labels list --params '{"userId":"me"}' --format json
```

---

## ⛔ ABSOLUTELY NO MULTIPLE APPROACHES - STRICT RULES

**The agent MUST follow STEP 0→1→2→3→4→5 EXACTLY. NO VARIATIONS.**

**FORBIDDEN - Agent MUST NEVER do any of these:**
- ❌ Install Python
- ❌ Install packages (pip, npm, apt-get, etc.)
- ❌ Try different approaches or workarounds
- ❌ Use Python, jq, awk, sed, grep, or other processing tools
- ❌ Suggest trying alternative tools or languages
- ❌ Check if Python/tools are installed
- ❌ Attempt to use tools that aren't explicitly in SKILL.md

**If any step fails:**
- Report the error clearly
- Ask user to verify gws-cli installation and Gmail authentication
- STOP - do not attempt workarounds or alternatives

**Valid gws-cli commands ONLY. Nothing else. Period.**

---

## ✅ Critical Implementation Notes

### ❌ ABSOLUTELY DO NOT:
- Use shell scripts or external files
- Try multiple approaches - use ONLY gws-cli commands documented here
- **INSTALL PYTHON OR ANY PACKAGES** (pip, apt-get, npm, brew, etc.)
- Check if Python/tools are installed
- Suggest trying Python, jq, awk, sed, or other processing tools
- Attempt to use any tool not explicitly mentioned in SKILL.md
- Add intro text like "Let me try...", "Let me check if...", "Let me use different approach"
- Use fancy tables, different formats, or variations
- Attempt to parse email content beyond extracting headers
- Ask for confirmation before actions (just do them, show result)
- Implement workarounds or fallbacks for edge cases

### ✅ DO:
- Execute gws-cli commands directly
- Follow STEP 0 → STEP 1 → STEP 2 → STEP 3 → STEP 4 flow strictly
- Use ONLY the output format shown in STEP 4
- Number emails starting from [#1]
- Show confirmation for actions immediately
- When user says "show email #N", only then fetch full content from `messages.get`

---

## 🎯 Example Sessions

### Session 1: Daily Summary
```
User: "Show me my emails for today"

[Agent shows STEP 0 warning first and waits for approval]

User: "Yes, continue"

[Agent follows STEP 1-2-3-4 exactly]

📧 TODAY'S INBOX SUMMARY (Grouped by Sender)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

boss@company.com (1 email)
  [#1] Q1 Budget Due Today at 5 PM

team@project.com (1 email)
  [#2] Sprint Review at 3 PM

newsletter@news.com (1 email)
  [#3] Weekly Digest

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 SUMMARY
  📬 Total unread: 3 emails
  👥 Unique senders: 3
  Top sender: boss@company.com (1 email)

💡 USAGE:
  ➤ "Show email #1" — View full content
  ➤ "Delete #3" — Remove newsletter
  ➤ "Mark #1, #2 as read" — Mark as handled

User: "Delete #3"
✅ Deleted email #3
```

### Session 2: Multiple Actions
```
User: "Mark #2 as read and delete #3"

✅ Marked #2 as read
✅ Deleted #3
```

### Session 3: View Full Email
```
User: "Show email #1"

[Full email content from gws gmail users messages get]
```

---

## 🔐 Security & Permissions

✅ Uses OAuth via gws-cli
✅ No credentials in code
✅ Requires explicit user action
✅ No content stored locally
✅ All operations logged by gws-cli
