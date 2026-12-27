# Autonomous Business Auditor

**One command audits your whole business, tells you what is costing you customers, and then fixes it once you say yes.**

Autonomous Business Auditor is a slash command for [Claude Code](https://claude.com/claude-code). Type `/audit-business` and Claude finds your website, social profiles and competitors by itself. There are no forms to fill in and nothing to configure.

It works for any business: online stores, SaaS products, agencies, local services, creators, or an idea you are still building.

## What it does

1. **Discovers your business.** It reads the files in your project and searches the web for your site, socials, offer and pricing.
2. **Checks past fixes.** It re-tests anything still open from the last audit, so you never get the same advice twice.
3. **Audits every layer.** Website, code, mobile layout, checkout, copy, SEO, social profiles, pricing, and five direct competitors.
4. **Delivers a plain-English report.** What is wrong, why it is happening, how you compare with competitors, and a numbered list of fixes in priority order.
5. **Fixes it, with your approval.** Reply `yes` and it applies the changes across your code, website and social media accounts. You can skip any item by number.

## Install (about 2 minutes)

**You need:** [Claude Code](https://claude.com/claude-code), [Node.js](https://nodejs.org) and [Git](https://git-scm.com).

### 1. Give Claude a browser

Run this once. It makes the Playwright browser tool available in all your projects:

```bash
claude mcp add --scope user playwright -- npx -y @playwright/mcp@latest
```

Optional: if you have [uv](https://docs.astral.sh/uv/) installed, add a faster page reader too:

```bash
claude mcp add --scope user fetch -- uvx mcp-server-fetch
```

### 2. Get the auditor

```bash
git clone https://github.com/mocherehq/autonomous-business-auditor.git
```

### 3. Copy it into your business project

Copy the `.claude` folder and `AUDIT_LOG.md` into your project's main folder.

**Mac or Linux:**

```bash
cp -R autonomous-business-auditor/.claude autonomous-business-auditor/AUDIT_LOG.md /path/to/your-project/
```

**Windows (PowerShell):**

```powershell
Copy-Item -Recurse autonomous-business-auditor\.claude, autonomous-business-auditor\AUDIT_LOG.md C:\path\to\your-project\
```

If your project already has a `.claude` folder, copy just `audit-business.md` into its `commands` folder.

**No code or website files?** Skip this step and run the command inside the cloned folder. If Claude can't work out which business is yours, it asks you one question.

## Run it

Open your project folder in a terminal and start Claude Code:

```bash
claude
```

Then type:

```
/audit-business
```

Read the report, then reply `yes` to apply everything, or something like `yes, but skip 3 and 7`.

## What to expect

- **Nothing on your site or accounts is changed before you approve.** During the audit, only `AUDIT_LOG.md` is updated.
- **You do the logins.** When a social account or dashboard needs a login or 2FA code, Claude pauses while you sign in through the browser.
- **Claude Code may ask for permission** before using some tools. That is its normal safety check.
- **Some platforms limit automated browsing.** If a site blocks a change, you may need to make that one by hand.
- **Commit your code first,** so any change is easy to undo.

## Your audit history

`AUDIT_LOG.md` stores your business profile and the status of every finding:

| Status | Meaning |
| --- | --- |
| `[PENDING]` | Found, not fixed yet |
| `[FIXED]` | Fixed and verified |
| `[IGNORED]` | You chose to skip it |

Run `/audit-business` again whenever you like. It picks up where it left off.

> **Is your project public?** Add `AUDIT_LOG.md` to your `.gitignore` before you commit. After an audit it contains details about your business and its weak spots.

## What's inside

```
autonomous-business-auditor/
├── .claude/commands/audit-business.md   # The /audit-business command
├── AUDIT_LOG.md                         # Business profile and audit history
├── .gitignore
├── LICENSE
└── README.md
```

## Contributing

Ideas and improvements are welcome. Open an issue or a pull request.

## License

[MIT](LICENSE). Free to use, change and share.
