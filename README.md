<!-- ============================================================================
     GENERATED REPOSITORY — DO NOT EDIT HERE.

     Every file in this repo is published from `skill/plugin/` in the private
     porter-mcp-server repo, by scripts/publish_plugin.py on each merge to
     master. Edit it THERE. Anything committed here is overwritten, silently,
     by the next merge.

     This is not hypothetical: edits made directly here on 2026-07-22 kept this
     repo serving a July skill under version 2.0.0 for seven weeks, while the
     source repo carried newer content under 1.1.0. See CONTRIBUTING.md.
     ========================================================================= -->

<div align="center">

# Porter Metrics for Claude

**Bring your marketing data into Claude — and let it do the work.**

Ask Claude about your Facebook, Google, TikTok, LinkedIn or GA4 numbers in plain
language and get real answers from your own accounts. Build a shareable report,
schedule a weekly export — all inside the chat.

[Install](#install-in-two-minutes) · [What you can ask](#what-you-can-ask) · [Connecting your accounts](#connecting-your-accounts) · [Your data & privacy](#your-data--privacy) · [Help](#getting-help)

</div>

---

## What this is

This is the official Porter Metrics plugin for Claude. Installing it does two
things at once, so everything works from your first message:

- 🔌 **Connects Claude to Porter** — your live marketing data from **25+ platforms**
  (Meta/Facebook Ads, Google Ads, GA4, TikTok, LinkedIn, Shopify and more),
  plus reports, saved analyses and a catalog of **750+ actions**.
- 🧠 **Teaches Claude how to use Porter well** — so it asks for the right things,
  reads your data correctly, walks you through any setup step, and recovers
  gracefully instead of guessing or giving up.

You don't need to be technical. If you can chat with Claude, you can use this.

---

## Install in two minutes

You'll need [Claude Code](https://www.claude.com/product/claude-code) (the Claude
app for your computer). In Claude, type these two commands:

```text
/plugin marketplace add portermetrics/porter
/plugin install porter-metrics@portermetrics
```

That's it. Claude will load the plugin and, the first time you ask for your
data, open a secure Porter sign-in page in your browser. Sign in once and you're
connected.

> **On claude.ai (web or desktop) instead of Claude Code?** You can add Porter
> there too — see **<https://mcp.portermetrics.com/install>** for every way to
> connect.

### If Claude says it can't reach Porter

If Claude ever needs to upload a file or open a report and is blocked from
reaching Porter's website, it will tell you exactly what to do: open
**Settings → Capabilities → Domains** and add **`*.portermetrics.com`**. That's a
one-time click that lets Claude talk to Porter's own site. You'll only see this if
you've turned on Claude's command sandbox — most people never hit it.

> Prefer to set it up ahead of time, or rolling this out to a whole team? Your
> admin can pre-allow `*.portermetrics.com` for everyone via managed settings —
> email [support@portermetrics.com](mailto:support@portermetrics.com).

---

## What you can ask

Once it's installed, just talk to Claude the way you'd brief a teammate:

| You say… | Claude does… |
| --- | --- |
| *"How much did we spend on Facebook Ads last week, by campaign?"* | Pulls the numbers live from your account and answers in the chat. |
| *"Which Google Ads campaigns have the worst cost per lead this month?"* | Reads your data, ranks it, and explains what stands out. |
| *"Blend my Facebook and Google spend into one daily view."* | Saves a reusable **blend** you can re-run any time. |
| *"Build me a shareable dashboard for this client."* | Creates a **hosted report** at a link you can send. |
| *"Email that report to the team every Monday at 9am."* | Sets up a recurring, automated send. |
| *"Pause the campaigns with a CPA over $40."* | Runs the action on the platform (after checking with you). |
| *"I don't see any of my accounts."* | Walks you through connecting your first one. |

If Porter can do it, you can ask for it in words — no menus, no exports, no
spreadsheets.

---

## Connecting your accounts

The first time you ask for data, Claude gives you a secure Porter link to open in
your browser. You sign in and pick the account (your Facebook page, Google Ads
account, and so on). After that, Claude can use it whenever you ask.

**Nothing connected yet is normal for a new setup** — it doesn't mean anything is
broken. Just say *"connect my Facebook Ads"* (or any platform) and Claude will
hand you the link to get started.

---

## Your data & privacy

- **You sign in yourself.** Claude connects to Porter through a secure sign-in in
  your browser. Your platform passwords are never shared with Claude.
- **Only your own accounts.** Claude sees the marketing accounts you connect —
  nothing else.
- **You stay in control.** Claude asks your permission for actions the normal way.
  The only domain it ever guides you to allow is Porter's own website
  (`*.portermetrics.com`), and only so uploads and hosted reports work — see
  [above](#if-claude-says-it-cant-reach-porter).
- Porter Metrics is **GDPR** compliant and **SOC 2 Type II** and **ISO 27001**
  certified. See <https://portermetrics.com> for details.

---

## Getting help

Porter is built right into Claude, so the fastest help is Claude itself:

- **Something looks wrong?** Just tell Claude — *"this looks like a Porter bug"* —
  and it can report it to our engineering team for you. Reported issues are
  normally fixed within **24 hours**.
- **Wish Porter did something it doesn't?** Say so, and Claude can pass a feature
  request to our product team (it'll show you the request and ask before sending).
- **Prefer a human?** Email **[support@portermetrics.com](mailto:support@portermetrics.com)**
  or visit **[portermetrics.com](https://portermetrics.com)**.

---

## What's inside this repo

<sub>For the curious — you don't need any of this to use the plugin.</sub>

This repository is a Claude plugin **marketplace**. Its `porter-metrics` plugin bundles:

- **`.mcp.json`** — connects Claude to the Porter MCP server at
  `https://mcp.portermetrics.com/lite-mcp` (secure sign-in handled automatically).
- **`skills/`** — how to use Porter and work with each platform: reports, audits,
  campaign changes and fixes. Claude opens each one only when your request needs it.
- **`commands/`** — shortcuts such as a weekly report or budget pacing.
- **`agents/`** — a marketing analyst, and a reviewer for changes before they go live.

```text
porter/
├── .claude-plugin/marketplace.json     # the marketplace catalog
└── plugins/porter-metrics/
    ├── .claude-plugin/plugin.json      # the plugin manifest
    ├── .mcp.json                       # the Porter MCP connection
    ├── skills/                         # how Claude uses Porter
    ├── commands/
    └── agents/
```

---

<div align="center">
<sub>Made by <a href="https://portermetrics.com">Porter Metrics</a> · the marketing operating system.</sub>
</div>
