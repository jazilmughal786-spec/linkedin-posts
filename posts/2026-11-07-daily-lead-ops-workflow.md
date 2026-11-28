# Lead ops is a copy-paste problem

*Posted on LinkedIn · around 7 Nov 2026*

I used to wonder leads ops was a list-building problem. But it's actually a copy-paste problem.

Every list goes through the same routine: clean the names, fix the email, remove duplicate leads, add every single person to the CRM, load them into the outreach tool, and after it update the sheet sk you know what happened.

I noticed that it's slow, easy to get wrong. One bad row or one duplicate can mean the wrong email goes to the wrong person.

So I build this workflow in n8n, with Claude code as my build partner. I shared my thought with it.

Every weekday at 9AM, it:
➡️ Pulls every lead marked "pending" from Google sheets
➡️ Cleans the data: trims names and lowercase emails
➡️ Removes duplicate and checks emal format
➡️ Marks invalid emails in the sheets so they never reache the CRM
➡️ Crates or update each contact in the hubspot
➡️ Tries to add the lead to a lemlist campaign
➡️ Writes the results back to the sheet
➡️ Logs the summary of the run

The part I like the most is how it handles the failure
• If hubspot fails, the leads stays "pending" and is retried on the next run.
• If lemlist fails, the leads is marked "manual push needed" and the run keeps going.
• One bad lead doesn't stop the whole batch.

What it solves:
✓ You don't have to enter data manually between tools
✓ Now clear CRM data, with contacts matched by email
✓ One that shows the status of every lead
✓ A daily routine that doesn't depends on someone remembering it

Next up: launching the campaign and measuring replies.

If you want me to build this for you
Dm me *build*
