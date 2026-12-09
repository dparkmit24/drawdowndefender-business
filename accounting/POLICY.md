# Categorization Policy — Drawdown Defender LLC

System of record: **QuickBooks Online** (Simple Start). Bank feeds: Mercury Checking, Mercury Credit, Mercury Savings.
This file defines how every recurring payee is booked. Items marked **OPEN** need a decision (see DECISIONS.md). Vendor register: VENDORS.md.

## 1. Owner money (never expenses or income)

| Pattern (bank text) | Direction | Book to | Notes |
|---|---|---|---|
| `M1 FINANCE MOFI ... DAVID S PARK` | In | **Owner investments** | Never Opening balance equity. |
| Transfer in from personal bank (e.g. Citibank) | In | **Owner investments** | |
| `COINBASE INC ... DAVID PARK` | Out | **Owner draws** | Personal crypto (D-2). |
| `VENMO; PAYMENT; DAVID PARK` | Out | **Owner draws** | |
| Transfer to personal bank | Out | **Owner draws** | |
| `ACTBLUE*` / political donations | Out | **Owner draws** | Non-deductible; never an expense. |
| Personal charge on business card/account | Out | **Owner draws** | Don't expense; reimburse or draw. |

## 2. Internal transfers (match both sides, no P&L)

| Pattern | Book as |
|---|---|
| `Mercury Credit; IO AUTOPAY` (checking out) ↔ `Mercury Checking; IO AUTOPAY` (card in) | **Card payment** Checking → Mercury Credit on the checking row; **match** the card row to it. |
| Checking ↔ Savings | **Transfer** |

## 3. Expenses

| Payee / pattern | Account | Notes |
|---|---|---|
| Aqua Funded (TAP*), Funded Trader Markets, Goat Funded Trader, FXIFY, InstantFunding | **Prop Trading Firm** | Challenge/eval fees. OPEN-2: tax treatment. |
| `LARK DASHBOARDS` | **Prop Trading Firm** | = Lark Funding (D-3). |
| MetaQuotes / MQL5.com | **Trading software & signals** | EA purchases; also the Janus signal copy ($30/mo). Each item < $2,500 → expense (de minimis). |
| `PAYME LTD` | **Trading software & signals** | = SignalStart signal-copy subscription fees (D-4). |
| `MY FXBOOK LTD` | **Trading software & signals** | SignalStart service fees ($1/$25 per account). Refunds (`MYFXBOOL LTD`, money in) → same account. |
| Think Huge (ForexVPS), Hetzner, AWS | **Hosting & infrastructure** | Operating, not COGS (OPEN-3 default). |
| IPRoyal, Decodo | **Hosting & infrastructure** | Proxies. |
| Healthchecks.io (Paddle, PayPal HCHK IO) | **Hosting & infrastructure** | Monitoring. |
| Anthropic (API + Claude sub) | **AI** | |
| Intercom, Google Workspace, QuickBooks, Adobe, Parallels, Microsoft | **Software subscriptions** | |
| Apple (`APPLE.COM/BILL`), Google One | **Software subscriptions** | 100% business (D-5). |
| Google Fi, Sonic.net | **Utilities** | 100% business (D-5). |
| 1-800Accountant, LegalZoom (incl. `ECM, A LEGALZOOM CO.`) | **Legal & professional services** | QBO wrongly suggests LegalZoom → income. Never accept. |

## 4. Income

| Pattern | Account |
|---|---|
| Mercury IO Cashback, Mercury promo bonuses | **Other business income (non-operating)** |
| Stripe/Link $0.01 account verification | **Other business income (non-operating)** — don't exclude; the penny stays in the bank (D-8). |
| Prop-firm payouts | OPEN-2 |
| Drawdown Defend product revenue | **Subscription revenue** / **Software and digital product sales** |

## 5. Rules of the road

1. Never accept a QBO suggestion of **Opening balance equity** after the opening date.
2. Never post anything to an expense for political donations — use Owner draws. (Political Contribution account is deactivated.)
3. Every new payee gets a row here before it gets a QBO bank rule.
4. Bank rules: **Standard** (suggest) by default; **AutoAdd** only for payees stable for 3+ months.
5. Don't use the COGS template accounts (Hosting and platform costs, Third-party software and APIs, etc.) until Drawdown Defend has revenue (OPEN-3).
6. No statements, receipts, tax docs, or account numbers in this repo. Receipts attach in QBO.
