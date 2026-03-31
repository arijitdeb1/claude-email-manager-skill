# gws-cli Setup Guide

This skill requires [gws-cli](https://github.com/googleworkspace/cli) — a CLI for Google Workspace APIs.

---

## 1. Install gws-cli

```bash
npm install -g @googleworkspace/cli
```

Verify:
```bash
gws --version
```

---

## 2. Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (e.g. `gws-cli`)

---

## 3. Configure OAuth Consent Screen

Navigate to **API & Services → OAuth Consent Screen**:

- App name: anything (e.g. `gws-cli`)
- User support email: your email
- Audience: **External**
- Add your email under **Test Users**
- Save

---

## 4. Create OAuth Credentials

Navigate to **API & Services → Credentials**:

- Click **Create Credentials → OAuth Client ID**
- Application type: **Desktop App**
- Name: anything
- Click **Create**, then **Download JSON**
- Copy the downloaded file to:
  ```
  ~/.config/gws/client_secret.json
  ```
  (Create the directory if it doesn't exist)

---

## 5. Enable Required APIs

Enable the **Gmail API** for your project:

- [Gmail API](https://console.developers.google.com/apis/api/gmail.googleapis.com/overview)

Optional (if you want other Google services):
- [Google Drive API](https://console.developers.google.com/apis/api/drive.googleapis.com/overview)
- [Google Sheets API](https://console.developers.google.com/apis/api/sheets.googleapis.com/overview)
- [Google Calendar API](https://console.developers.google.com/apis/api/calendar.googleapis.com/overview)

---

## 6. Authenticate

For full Gmail access (including permanent delete), use the full scope URL:

```bash
gws auth login --scopes "https://mail.google.com/"
```

A browser window will open — sign in and approve the requested permissions.

Verify authentication:
```bash
gws auth status
```

You should see your authenticated email address.

---

## 7. Re-authenticate (if needed)

If you previously authenticated without the correct scope:

```bash
gws auth logout
gws auth login --scopes "https://mail.google.com/"
gws auth status
```

---

## Troubleshooting

**`gws: command not found`**
- Ensure npm global bin is in your PATH
- Try: `npm install -g @googleworkspace/cli` again

**`Gmail not authenticated`**
```bash
gws auth login --scopes "https://mail.google.com/"
```

**`Permanent delete fails`**
- You need the `https://mail.google.com/` scope, not just `gmail`
- Logout and re-login with the full scope URL above

**`No emails returned`**
- Test directly:
  ```bash
  gws gmail users messages list --params '{"userId":"me","q":"is:unread after:today"}' --format json
  ```
