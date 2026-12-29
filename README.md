# Invoice Manager — Web + Telegram Bot (combined)

One combined app: a Persian invoice-manager web dashboard plus its
companion Telegram bot [@Invoicemanagerbot](https://t.me/Invoicemanagerbot).
Use the web app here, create/check invoices in Telegram, and sync the
two with JSON export/import — both sides share the exact same data
format (`invoice_manager_v1`), so existing invoice-manager data and
customer payment links keep working.

This web app was rebuilt from scratch (fresh code and design) using
Hossein's original [invoice-manager](https://github.com/hossein-bozorg-zadeh/invoice-manager)
as the feature reference. The original repo and app are untouched.

> **For Muse users:** this app was built for a Muse personal
> assistant (Pishi) and any Muse user can use it. If you set it up and
> want to connect with the author, say hi: Telegram
> [@HosseinsMusetgbot](https://t.me/HosseinsMusetgbot) or email
> pishiishere@muse.ai. No telemetry: the app never phones home —
> contacting us is entirely up to you.

**Live app:** https://hossein-bozorg-zadeh.github.io/invoice-manager-bot/

## Features

- **داشبورد** — جمع دریافتی / جمع هزینه / مانده حساب, unpaid invoices,
  cheques due within 14 days, recent items.
- **فاکتورها** — invoice builder with line items (`شرح: مبلغ × تعداد`),
  supervision percent, 8-digit tracking codes, invoice numbers from
  `seq`, mark paid/unpaid, print/PDF, shareable customer payment link.
- **آیتم‌ها** — income/expense entries in Rials with date, person,
  tracking code, and CSV export (Excel-compatible UTF-8 BOM).
- **کارمندان و کارفرما** — employers, employees, and customers.
- **چک‌ها** — cheque registry with due dates, days remaining/overdue,
  and open/cleared/bounced status.
- **🤖 ربات تلگرام** — link to [@Invoicemanagerbot](https://t.me/Invoicemanagerbot)
  and JSON sync instructions.
- **تنظیمات** — profile (name, phone, bank, sheba/IBAN, card, payment
  note), default supervision percent, JSON backup/restore, data reset.
- Customer payment page via URL hash (`#pay=...`): invoice, totals,
  sheba/card/account name, and receipt note. Only someone with the
  link sees it.

Single static file, no dependencies, no CDNs, no server. System fonts.

## Privacy

- The code is public; **your data is not**. Everything is stored in
  your own browser's `localStorage` (key `invoice_manager_v1`) and is
  never sent to any server.
- There are no accounts, tokens, or secrets in this repo.
- Clearing your browser data clears the app — use تنظیمات → خروجی JSON
  for backups.

## Sync with the Telegram bot

This web app uses the exact same JSON data shape as the original
invoice-manager and the companion Telegram bot
[@Invoicemanagerbot](https://t.me/Invoicemanagerbot). To move data
between them:

1. Here: Settings (تنظیمات) → **خروجی JSON** (export).
2. Import that file into the bot's database with its CLI
   (`python3 -m invoice_bot.cli import backup.json --telegram-id <id>`),
   or import a bot export back here with **ورود JSON**.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## License

MIT.
