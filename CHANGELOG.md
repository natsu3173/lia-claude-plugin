# Changelog

Every version of the Lightem plugin for Claude. Claude installs a new version
when `version` in `plugins/lightem/.claude-plugin/plugin.json` changes.
Changes to the Lightem connector itself (new reports, record kinds or rules)
reach Claude as soon as the server is updated, without reinstalling. They are
listed under the release that follows them.

## 1.3.0 (2026-12-15)

- New skill `lia-investors`: use for Lightem Investors work.
- Updated the plugin's README.
- The Lightem connector changed in Accounting and statements, Prepared records
  and Connection, sign-in and limits. Claude gets these changes from the
  server, without reinstalling.
- Investors from Claude: ask what you owe your investors, who is due, or for
  one placement's contract with its checks and vouchers.
- Draft new payments, check numbers, paid marks, rollovers, early endings and
  cancellations for Investors, saved only when you confirm.
- Make an investor payment's payable voucher (always waiting for its
  approvers) and, for Treasury, its check voucher.
- Reconcile Investors with Disbursements, the books and your bank statement.

## 1.2.1 (2026-12-14)

- The plugin is now named `lightem`, ready for Claude's directory. Its
  skills keep their names (`lia-reports` and the rest). If you added
  this marketplace before, uninstall `lia` and install `lightem`.
- Skill descriptions are written as quoted text, so every Claude app reads
  them in full. A description with a colon in its examples could be cut.
- The icon moved to `.claude-plugin/icon.png`, where the directory looks.

## 1.2.0 (2026-12-14)

- First release on GitHub. Installing the plugin also adds the Lightem
  connector (`.mcp.json`), so Claude asks you to sign in to Lightem the first
  time it is used.
- Skills for reports and dashboards, setup and chart of accounts, accounting,
  sales, inventory, fixed assets, hotel, automotive and school records, bank
  reconciliation, BIR reports, books checks, report fixes, approvals,
  settings, documents (PDF and slides in your business unit's colours), and
  `lia-switch-account` to sign out or switch to another company or
  person.
