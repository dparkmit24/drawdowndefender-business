# Categorization Policy — Drawdown Defender LLC

System of record: **QuickBooks Online** (Simple Start). Bank feeds: Mercury Checking, Mercury Credit, Mercury Savings.
This file defines how every recurring payee is booked. Items marked **OPEN** need a decision (see DECISIONS.md). Vendor register: VENDORS.md.

## 1. Owner money (never expenses or income)

| Pattern (bank text) | Direction | Book to | Notes |
|---|---|---|---|
| `M1 FINANCE MOFI ... DAVID S PARK` | In | **Owner investments** | Not Opening balance equity. Reclass the 10/26 $10,799.99 already posted to OBE. |
| `COINBASE INC ... DAVID PARK` | Out | **Owner draws** | OPEN-1: unless the LLC itself holds/trades crypto. |
| `VENMO; PAYMENT; DAVID PARK` | Out | **Owner draws** | |
| Transfer to personal bank | Out | **Owner draws** | |
| Personal charge on business card/account | Out | **Owner draws** | Don't expense; reimburse or draw. |

## 2. Internal transfers (match both sides, no P&L)

| Pattern | Book as |
|---|---|
| `Mercury Credit; IO AUTOPAY` (checking out) ↔ `Mercury Checking; IO AUTOPAY` (card in) | **Card payment**, Checking → Mercury Credit |
| Checking ↔ Savings | **Transfer** |

## 3. Expenses

| Payee / pattern | Account | Notes |
|---|---|---|
| Aqua Funded, Funded Trader Markets, Goat Funded Trader, FXIFY, Payme Ltd | **Prop Trading Firm** | Challenge/eval fees. OPEN-2: tax treatment. Payme Ltd assumed prop-firm processor — confirm. |
| MetaQuotes / MQL5.com | **Trading software & signals** (new) | EAs, signals. Each item < $2,500 → expense under de minimis safe harbor. |
| Myfxbook | **Trading software & signals** | Refunds (money in) → same account, negative. |
| Think Huge (ForexVPS), Hetzner, AWS | **Hosting & infrastructure** (new, operating) | OPEN-3: currently COGS. |
| IPRoyal, Decodo | **Hosting & infrastructure** | Proxies. |
| Healthchecks.io (Paddle, PayPal HCHK IO) | **Hosting & infrastructure** | Monitoring. |
| Anthropic (API + Claude sub) | **AI** | Existing custom account. |
| Lark Dashboards | **OPEN-4** | $6,439.99 since 10/28 — what is it? |
| Intercom | **Software subscriptions** | |
| Google Workspace, QuickBooks, Adobe, Parallels, Microsoft | **Software subscriptions** (or Office expenses) | |
| 1-800Accountant, LegalZoom | **Legal & professional services** | QBO wrongly suggests LegalZoom → income. Never accept. |
| Google Fi, Sonic.net, Apple, Google One | **OPEN-5** mixed-use | Business-use % only, or owner draw. |

## 4. Income

| Pattern | Account |
|---|---|
| Mercury IO Cashback, Mercury promo bonuses | **Other business income (non-operating)** |
| Stripe/Link $0.01 account verification | Exclude |
| Prop-firm payouts | OPEN-2 |
| Drawdown Defend product revenue | **Subscription revenue** / **Software and digital product sales** |

## 5. Rules of the road

1. Never accept a QBO suggestion of **Opening balance equity** after the opening date.
2. Never post anything to **Political Contribution** as an expense — non-deductible; use Owner draws.
3. Every new payee gets a row here before it gets a QBO bank rule.
4. Bank rules: **Standard** (suggest) by default; **AutoAdd** only for payees stable for 3+ months.
5. No statements, receipts, tax docs, or account numbers in this repo. Receipts attach in QBO.
