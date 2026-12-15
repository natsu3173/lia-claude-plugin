# Lightem for Claude

Lia's skills and the Lightem connector for Claude. With them, Claude
works on your company's Lightem records with your own Lightem sign-in. It sees
only the business units and screens that your roles in Lightem open.

- **Reports and dashboards.** Profit and loss, balance sheet, cash flow,
  financial health, sales, POS, inventory and restocking, receivables and
  payables aging, BIR reports, and the Sales, IMS, Fixed Assets, Hotel,
  Automotive and School dashboards. Claude names the report and the period
  for every figure.
- **Checks and reconciliations.** Bank reconciliation against your statement
  file, books checks, receivables and payables against their control
  accounts, and supplier or customer statements.
- **Records as drafts.** Setup, chart of accounts, sales, inventory, fixed
  asset, hotel, automotive and school records, prepared from a list, file,
  photo or message. Nothing is saved until you check the rows.

## Before you start

1. Your company uses Lightem on a PRO, PREMIUM or UNLIMITED plan.
2. A super admin has turned on the connector in Lightem › Claude › Settings.
3. You hold the AI-CLAUDE-CONNECTOR role in Lightem, or you are a super admin.

## Install

**Claude (web, desktop and Cowork).** Once Lightem is listed in Claude's
directory, search for Lightem under Connectors or Plugins. You can also go to
Customize › Plugins › Add › Add marketplace, enter `natsu3173/lia-claude-plugin`, and install
**lightem**.

**Claude Code.**

```
/plugin marketplace add natsu3173/lia-claude-plugin
/plugin install lightem@lightem
```

The first time Claude uses Lightem, it opens the Lightem approval page. Sign
in with your company code and your own account, then approve. Claude now
works as you, in that company. To sign out or switch to another company or
person, ask Claude "sign me out of Lightem" (skill `lia-switch-account`).

## Skills

- `lia-accounting`: Use for Lightem Accounting and Accounting Setup work.
- `lia-approvals`: Use when the person asks about approvals waiting for them in Lightem.
- `lia-automotive`: Use for Lightem Automotive (garage) work.
- `lia-bank-recon`: Use when the person wants to reconcile a bank account in Lightem against a bank statement they give (CSV, Excel, PDF, a photo or a pasted table).
- `lia-bir-reports`: Use when the person asks for BIR tax reports from Lightem.
- `lia-books-check`: Use when the person wants the Lightem books checked or receivables and payables reconciled.
- `lia-chart-of-accounts`: Use when the person wants to add or change accounts in the Lightem chart of accounts.
- `lia-dashboard`: Use when the person wants Lightem's Dashboard hub analysed or turned into a dashboard.
- `lia-documents`: Use when the person wants Lightem figures as a file to keep, print, send or present.
- `lia-fixed-assets`: Use for Lightem Fixed Assets work.
- `lia-hotel`: Use for Lightem Hotel work.
- `lia-inventory`: Use for Lightem inventory (IMS) work.
- `lia-investors`: Use for Lightem Investors work.
- `lia-report-fixes`: Use when the person wants Lightem's statements or reports made right, or modules reconciled with the books.
- `lia-reports`: Use when the person asks about figures in Lightem.
- `lia-sales`: Use for Lightem Sales work.
- `lia-school`: Use for Lightem School work.
- `lia-settings`: Use when the person wants Lightem's Settings checked, explained or changed.
- `lia-setup`: Use when the person wants to add or edit Lightem setup records from a list, file, photo or message.
- `lia-switch-account`: Use when the person wants to sign out of Lightem, or to work as another company or another person.

## What this plugin runs and sends

- The plugin is made of instructions (the `skills` folder) and the address of
  the Lightem connector (`.mcp.json`): `https://lightemsupport.com/api/mcp.php`. It runs no program on
  your computer and fetches nothing else.
- Everything goes through the Lightem connector, with your sign-in. Each call
  is checked against your roles, your business units and your company's plan,
  and is written to your company's activity log in Lightem › Claude ›
  Activity.
- Customer contact details are never returned, and cashiers are shown under
  pseudonyms.
- Records are prepared as drafts first. A draft is saved only when you
  confirm in Claude and your company allows saving from Claude, or when you
  press Save in Lightem › Claude › Drafts. Posting, voiding and deleting
  stay on Lightem's screens.

## Updates

New versions are listed in [CHANGELOG.md](https://github.com/natsu3173/lia-claude-plugin/blob/main/CHANGELOG.md).
Plugins from the Claude directory update on their own. In Claude Code, turn
on auto-update for the lightem marketplace under `/plugin` ›
Marketplaces, or run `/plugin marketplace update lightem`.

## Privacy

See the [privacy policy](https://github.com/natsu3173/lia-claude-plugin/blob/main/PRIVACY.md).

## Support

E-mail Lightem2023@gmail.com or visit https://lightemtorchph.app. How-to guides are in Lightem's
tutorials: https://www.lightemtorchph.app/tutorials.

Lightem Solutions Inc.
