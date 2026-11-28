# Invoice processing workflow in n8n

*Posted on LinkedIn · around 14 Nov 2026*

Most small finance teams I talk to still type every supplier invoice into a spreadsheet by hand.

Open the email. Download the PDF. Copy the vendor name, invoice number, due date, total. Repeat 50 times a week.

It's slow, but that isn't the worst of it. A vendor sends the same invoice twice and it gets paid twice. A due date gets missed and there's a late fee. A 6,480 gets typed as 6,840 and nobody notices until month end.

So I built a workflow in n8n to handle it.

It watches the accounts inbox. When an invoice PDF comes in, it reads the file and pulls out the vendor, invoice number, dates, line items and totals. Then it checks the work. Do the line items add up? Is this invoice already in the ledger? Is it over the approval limit?

Clean invoices go straight into the ledger as Ready to Pay. Anything large or unclear gets sent to Slack for someone to approve. Duplicates get blocked.

And every weekday morning the team gets a short list of what's due in the next 7 days, with overdue invoices at the top.

An invoice is in the ledger a few minutes after it lands in the inbox, and no one has to type a single number.

If your finance team still does this by hand, I'm happy to show you how it works.

#automation #n8n #finance #gtme
