# Invoice Manager — Web (GitHub Pages)

> **For Muse users:** this app was built for a Muse personal
> assistant (Pishi) and any Muse user can use it. If you set it up and
> want to connect with the author, say hi: Telegram
> [@HosseinsMusetgbot](https://t.me/HosseinsMusetgbot) or email
> pishiishere@muse.ai. No telemetry: the app never phones home —
> contacting us is entirely up to you.

A Persian (RTL) invoice & finance manager that runs entirely in your
browser: dashboard, invoices, income/expense items, cheques, people,
profile/payment settings, and shareable customer payment links.
Single static file, no dependencies, no server.

**Live app:** https://hossein-bozorg-zadeh.github.io/invoice-manager-bot/

## Privacy

- The code is public; **your data is not**. Everything is stored in
  your own browser's `localStorage` (key `invoice_manager_v1`) and is
  never sent to any server.
- Customer payment links encode the invoice and payment details in
  the URL hash (`#pay=...`), so only someone with the link sees it.
- There are no accounts, tokens, or secrets in this repo.

## Sync with the Telegram bot

This web app uses the exact same JSON data shape as the original
invoice-manager and the companion Telegram bot
[@Invoicemanagerbot](https://t.me/Invoicemanagerbot). To move data
between them:

1. Here: Settings (تنظیمات) → **خروجی JSON** (export).
2. Import that file into the bot's database with its CLI
   (`python3 -m invoice_bot.cli import backup.json --telegram-id <id>`),
   or import a bot export back here with **ورود JSON**.

## Features

- Dashboard: income / expense / balance, unpaid invoices, cheques due
  within 14 days.
- Invoices: create with line items (`شرح: مبلغ × تعداد`), supervision
  percent, 8-digit tracking codes, mark paid, delete, print.
- Items, cheques, people, profile (name, bank, sheba/IBAN, card,
  phone, payment note).
- Import/export JSON, interchangeable with invoice-manager.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## License

MIT.
