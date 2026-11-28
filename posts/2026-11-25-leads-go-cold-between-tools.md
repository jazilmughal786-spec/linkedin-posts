# Leads go cold between tools

*Posted on LinkedIn · 25 Nov 2026*

Every company I talk to has the same problem, and it's not "we need more leads."

It's this: the leads they already have go cold between tools.

A prospect fills a form. It lands in a spreadsheet. Someone copies it into the CRM a day later. Nobody knows who owns it. The email sequence never starts. By the time sales calls, the buyer has moved on.

Nothing is broken on its own. Marketing's tool works. Sales' tool works. The gaps between them are where the revenue leaks.

That gap is the job of a GTM engineer. We don't run the campaigns. We build the plumbing so that:

→ A lead gets enriched the moment it appears
→ It's deduplicated and routed to the right owner automatically
→ The right sequence starts without anyone clicking anything
→ Every step is logged, so you can see where deals stall

Tools like Clay, n8n, HubSpot and Lemlist are just the parts. The real work is deciding what should happen, in what order, with what rules.

A question I get a lot (and a real one):

"Our HubSpot is full of duplicate contacts after we started importing leads from Clay. How do we stop it?"

Answer: Don't create contacts. Upsert them. HubSpot treats email as the unique ID for a contact and domain as the unique ID for a company. So before your workflow writes anything, search by email. If a match exists, update it. If not, create it. Also, normalise emails to lowercase and trim spaces first, or "Sam@Acme.com " and "sam@acme.com" can slip past your checks. Do this once, at the entry point of the workflow, and the duplicates stop at the source instead of you cleaning them monthly.

Fixing the data at the door beats cleaning it after it's inside.

If your team is generating leads but not converting them, look at the handoffs before you spend more on top-of-funnel.

What's the leakiest handoff in your funnel right now?

#GTMEngineering #RevOps #HubSpot #Automation #Clay
