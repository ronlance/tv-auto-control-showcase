# TV Auto Control (Showcase)

A desktop app that receives TradingView trading signals and runs them through validation, read-only account binding, and supervised execution on an XM demo account.

Demo accounts only. No real-money trading, no unattended trading, and the app never generates or edits signals by itself.

## What it does
- Receives and normalizes external TradingView signals
- Validates every signal and checks account state before anything runs
- Reads MT4 data through a local read-only route
- Offline signal checks, simulated previews, and controlled read-only verification

## How it was built
- Desktop UI in Python + PySide6
- Grok took part in development and served as an independent reviewer, auditing code changes, risk boundaries, and test evidence
- Every change is gated by decision logs, a risk register, and frozen checksum manifests

## Status
In development, not production ready. Source code is private; this repo only shows the project.

## Screenshots
Account settings (account number and server stored locally, never the password):
![Account settings](screenshots/account-settings.png)

Alerts (simulation only, never places orders):
![Alerts](screenshots/alerts.png)
