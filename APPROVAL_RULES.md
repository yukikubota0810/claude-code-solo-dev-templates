# Approval rules: where AI works alone, and where it stops

The goal is simple: you should not become the bottleneck.
If the AI asks permission for everything, work stops every time you look away.
If it asks for nothing, one bad command can hurt real users.

## The line I use

**Ask me first (always):**

1. Production — deploys, migrations on the live database, server settings
2. Money — anything that charges, refunds or changes a subscription
3. Deletion — data, files, branches, accounts
4. The outside world — emails, messages, webhooks, posts, calls to real third-party APIs
5. Contracts — signing up for or changing a paid service

**Go ahead (no need to ask):**

- Writing and changing code on a feature branch
- Running tests and the local app
- Refactoring, as long as the tests stay green
- Updating docs and the work log
- Opening a pull request

## How approval works in practice

- The AI writes "Waiting for approval" in the ticket and explains what it wants to do and why.
- I approve or reply on the ticket, from my laptop or my phone.
- The decision stays recorded next to the work, so the next session can see it.

## What changed after I set this line

- Work stopped waiting on me for routine steps.
- I was asked to confirm far less often.
- I could leave sessions running and check in from my phone.
- Overall speed went up, and I worried less.

Adjust the list to your own risk. The five categories above are a good default for a solo developer.
