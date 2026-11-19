# ShekelSync — Community Wiki

> **Your finances. One place. Your computer.**  
> An open-source, local-first personal finance desktop application built for Israel.

[Website](https://shekelsync.com) · [Download](https://github.com/AvnerAdda/shekelsync/releases) · [Source code](https://github.com/AvnerAdda/shekelsync) · [Report a bug or request a feature](https://github.com/AvnerAdda/shekelsync/issues)

---

## Welcome

ShekelSync brings your Israeli bank and credit-card activity, spending, financial plans, and wealth overview into a single desktop app. It is designed to help you understand where your money goes, what is coming next, and which decisions fit your goals—without putting your financial database on a ShekelSync cloud server.

**What makes it different**

- **Built for Israel:** uses the open-source `israeli-bank-scrapers` ecosystem for supported Israeli banks and credit-card companies.
- **Local-first:** your financial records are stored in SQLite on your own computer.
- **Planning, not just tracking:** understand spending, plan budgets, savings goals, debt payments, mortgages, and future cash flow.
- **Optional AI:** enable AI-assisted analysis with your own provider key if you choose.
- **Open source:** explore the code, propose features, and help improve the app.

## Install and get started

1. Download the latest installer from [GitHub Releases](https://github.com/AvnerAdda/shekelsync/releases).
2. Install ShekelSync on **Windows** (`.exe`), **macOS** (`.dmg`), or **Linux** (`.AppImage`). Unsigned builds may require a first-launch approval in your operating system's security settings.
3. Launch the app, add a supported financial institution, and follow the institution's authentication flow.
4. Run your first sync, then verify the displayed balances and transactions.
5. Review transaction categories and any bank/card payment pairings before interpreting your spending totals.
6. Explore **Home**, **Review**, **Activity**, **Plan**, **Wealth**, and **Settings**.

> **Important:** use installers from the official repository's releases page. Verify financial information against your institution's own records, particularly after a failed or incomplete sync.

## Explore the features

| Area | Purpose |
| --- | --- |
| **Home** | Get a consolidated financial overview, cash-flow information, and balance projections. |
| **Review** | Check items needing your attention and investigate discrepancies. |
| **Activity** | Browse, search, and categorize imported transactions. |
| **Plan** | Track spending targets, available-to-spend estimates, goals, and what-if scenarios. |
| **Wealth** | Examine assets, investments, debts, and real-estate/mortgage planning. |
| **Settings** | Configure institutions, syncing, privacy, data exports, backups, and optional integrations. |

### Spending insights

Understand what you spend across categories. Review merchants, transaction histories, and trends. Correcting categories and reconciling matching bank and card entries helps avoid misleading totals.

### Cash-flow forecasting

**Home → Projection** displays projected balances over a selectable horizon with confidence tiers for expected cash flows. **Plan → Available to spend** estimates what remains after anticipated spending, card commitments, goal reserves, and a cash buffer. Forecasts depend on the completeness and freshness of your imported data and are estimates, not guarantees.

### Goals and scenarios

In **Plan**, set targets and savings goals with dates, saved amounts, and contributions. Compare hypothetical one-time or recurring cash changes without modifying actual transaction history.

### Wealth and real estate

Explore debt repayment strategies and investment tracking. The repository also documents tools for properties, multiple mortgage tracks, prepayments, repayment schedules, stress scenarios, and sale break-even estimates. Available screens can vary by release.

### Optional AI assistant

AI-related features are optional and disabled by default. If enabled, they require your own third-party AI provider API key. The app applies anonymization and uses configurable data permissions, but permitted financial context may be transmitted to that provider. Review the [privacy policy](https://github.com/AvnerAdda/shekelsync/blob/main/PRIVACY.md) before enabling it.

## Bank and credit-card support

ShekelSync depends on [israeli-bank-scrapers](https://github.com/eshaham/israeli-bank-scrapers) to access supported Israeli providers. Institutions can change their websites or authentication flows and interrupt synchronization. Check the [website](https://shekelsync.com) and the app for the current provider list, and report connection problems on [GitHub Issues](https://github.com/AvnerAdda/shekelsync/issues).

**Never include passwords, OTP codes, account numbers, or unredacted financial records in an issue.**

## Privacy: what local-first actually means

- Transactions, balances, and financial planning records live in a **local SQLite database**, not on a ShekelSync financial-data server.
- Bank/card credentials are encrypted at rest with **AES-256-GCM**, with the key normally protected by your operating-system keychain.
- **The financial SQLite database itself is not encrypted at rest.** Protect your computer with OS account security and full-disk encryption such as BitLocker, FileVault, or LUKS.
- Financial institution syncs connect directly to the institution.
- Optional AI, Telegram, and opt-in anonymous usage statistics can send limited data to third parties when enabled/configured. Review exactly what each feature transmits before using it.
- Local exports and backups may contain sensitive financial data; secure them accordingly.

Full details: [PRIVACY.md](https://github.com/AvnerAdda/shekelsync/blob/main/PRIVACY.md) · [SECURITY.md](https://github.com/AvnerAdda/shekelsync/blob/main/SECURITY.md).

## FAQ

**Is ShekelSync free?**  
The open-source desktop app is free to download. Optional third-party services, including AI API usage, may cost money.

**Does it require a cloud account to store my finances?**  
No ShekelSync-hosted service collects your local financial database. Bank syncing and optional third-party integrations still use network connections as described in the privacy policy.

**Can I use the app without AI?**  
Yes. The AI assistant is optional.

**Why are transactions or balances missing?**  
Check the last successful sync, the institution's authentication status, pending card activity, and any matching between credit-card settlements and bank payments. Account connections can break when provider websites change.

**Can I back up or export my information?**  
Yes. ShekelSync supports local database backups and CSV/JSON exports. Exports and database backups serve different purposes; store both securely.

**Is this financial advice?**  
No. ShekelSync is a personal-finance tracking and planning tool. Review investment, debt, and tax decisions independently.

## Follow updates and contribute

This project is built in public. GitHub is the central place for its source code, releases, requests, and contributions.

- **Get notified of changes:** select **Watch** on the [repository](https://github.com/AvnerAdda/shekelsync) and choose the notification categories you prefer.
- **Support the project:** [Star ShekelSync](https://github.com/AvnerAdda/shekelsync).
- **See what is new:** read [Releases](https://github.com/AvnerAdda/shekelsync/releases) and [CHANGELOG.md](https://github.com/AvnerAdda/shekelsync/blob/main/CHANGELOG.md).
- **Request a feature or report a bug:** open a [GitHub Issue](https://github.com/AvnerAdda/shekelsync/issues). Describe your use case, expected behavior, and what would make the feature useful.
- **Contribute code or documentation:** follow [CONTRIBUTING.md](https://github.com/AvnerAdda/shekelsync/blob/main/CONTRIBUTING.md).
- **Report a security vulnerability:** use the *private* process in [SECURITY.md](https://github.com/AvnerAdda/shekelsync/blob/main/SECURITY.md); do not post exploit details publicly.

**Question for the community:** What's the one feature that would make ShekelSync genuinely useful to you? Tell us through [GitHub Issues](https://github.com/AvnerAdda/shekelsync/issues).

## For developers

ShekelSync uses an **Electron** desktop shell, a **React/Vite** renderer, a local API and a **SQLite** database. The repository contains the developer setup, tests, security checks, and release workflow.

Read the [README](https://github.com/AvnerAdda/shekelsync/blob/main/README.md) and [contributing guide](https://github.com/AvnerAdda/shekelsync/blob/main/CONTRIBUTING.md) before starting a contribution.

## License

ShekelSync is available under **AGPL-3.0-or-later**, with a separate commercial licensing option. Refer to [LICENSE](https://github.com/AvnerAdda/shekelsync/blob/main/LICENSE), [commercial terms](https://github.com/AvnerAdda/shekelsync/blob/main/LICENSE-COMMERCIAL.md), and [trademark information](https://github.com/AvnerAdda/shekelsync/blob/main/TRADEMARKS.md).

---

*Community guide inspired by [shekelsync.com](https://shekelsync.com) and the current repository documentation. Release behavior and financial institution availability can change; refer to the latest version and official policies.*
