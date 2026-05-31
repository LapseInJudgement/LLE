# Lev Ledger Engine (.NET / PostgreSQL)

Lev Ledger is a high-performance, hyper-localized transaction engine and back-office middleware designed to solve the multi-currency reconciliation crisis face by businesses operating in dual-currency, cash-heavy economies like Lebanon. 

Instead of forcing businesses to adopt complex, bloated ERP systems, this nimble software acts as a financial middleware layer that captures operational data from daily sales, automates complex currency conversions in real-time, and securely logs multi-drawer assets.

## 🚀 Key Problems It Solves
* **The Multi-Currency Nightmare:** Automatically reconciles split-currency payments (e.g., a single transaction paid partially in Fresh USD and parallel-market LBP) using a locked transaction-timestamp exchange rate.
* **Fragmented Operational Drawers:** Tracks live balances across distinct physical vaults, cash registers, and local digital e-wallets (such as Whish Money, OMT, or Tap Payments) from a unified backend dashboard.
* **The WhatsApp Logistics Chaos:** Includes an automated asynchronous text-parser (via webhook/API wrapper) that reads unformatted delivery driver updates from messaging channels and structures them into valid database transactions, eliminating manual data entry.

## 🛠️ The Tech Stack & Architecture
Built with an enterprise-first mindset to ensure data integrity, atomicity, and zero rounding errors during volatile currency fluctuations:
* **Backend:** ASP.NET Core Web API (C# / .NET) with JWT Role-Based Authentication.
* **Database:** PostgreSQL / MS SQL Server utilizing high-precision `DECIMAL(18,4)` data types to prevent floating-point financial errors.
* **Database Automation:** Built-in PL/pgSQL database triggers that auto-calculate equivalent totals and modify drawer metrics instantaneously upon transaction insertion.
* **Integration Gateways:** Progression-ready architecture transitioning seamlessly from manual entry/SMS gateways to direct corporate API webhooks (Whish Pay / OMT).

## 📊 How It Works (The Progress Pipeline)
1. **Phase 1 (Semi-Automated / Current):** Cashiers or drivers log basic data via a simple UI form or text string. The backend triggers handle 100% of the parallel-market exchange math, ledger auditing, and storage.
2. **Phase 2 (Fully Automated / Future):** External webhooks listen for incoming provider pings, verifying cryptographic signatures and updating regional store floats with zero human data-entry.

Done by yours truly ahmad kawkab.
