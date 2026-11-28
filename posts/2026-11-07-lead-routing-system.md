# Lead routing and scoring system in n8n

*Posted on LinkedIn · around 7 Nov 2026*

I gave my workflow 20 leads. It rejected 7 of them, and that was the right call.

Most CRMs don't have a data problem at the start. They get one when every list gets imported without anyone checking it.

So I built a lead routing system in n8n, with 18 nodes running every weekday. Here's what it does:

1. Pulls up to 50 pending leads from a queue
2. Loops through them one at a time
3. Cleans names and validates emails
4. Rejects anything without a usable email, including info@ style addresses
5. Checks HubSpot first, so existing customers aren't treated as new leads
6. Scores each lead from 0 to 100 with JavaScript, based on intent, seniority, role fit and company size
7. Uses a Switch node to route them: customer, hot, warm, nurture or disqualified
8. Updates HubSpot and logs every decision with the reason behind it

On a list of 20 automation engineers, it took about 18 seconds:
→ 12 warm
→ 1 nurture
→ 7 rejected for having no email

Two details I care about most:

It explains its scores. Every lead is logged with reasons like "role match, senior title" instead of just a number.

It doesn't overwrite good data. If a contact already has a score in HubSpot, that score stays. My first version would have downgraded leads that had already been scored.

GTM engineering isn't about adding more tools. It's about building systems that make good decisions every day without anyone having to babysit them.

What's the first check you'd add before a lead reaches your CRM?
Want me to build
Dm me *Build*

#GTMEngineering #RevOps #n8n #HubSpot #SalesAutomation
