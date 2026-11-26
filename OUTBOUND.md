# Freelance outbound — standing routine

**The rule:** every day, 10 new prospects with a reachable email, 10 drafted emails, one approval, then send. Nothing goes out without an explicit go-ahead on that batch.

**The other rule:** first contact never mentions money. Help first, trust second, work third. See *Positioning* below before writing any email.

## Daily loop

1. **Find 10** — early-stage or small companies with a public contact address.
2. **Verify** — the email exists, the company is active, and one true, specific observation per prospect. No observation, no email.
3. **Draft** — one true observation, one useful offer of help, no price, no pitch. See *Positioning* below.
4. **Approve** — I show the batch, Subrat says go or edits. Sent emails are sent, not scheduled.
5. **Send + log** — record date, company, contact, hook, outcome in the table below.
6. **Follow up** — touch 2 on day 4, touch 3 on day 10, touch 4 on day 21. Nothing on day 1 counts as done until the follow-ups exist.

## Positioning: help first, money never first

Subrat's instruction, 2026-11-27: **the first email never asks for money.** No price, no "I do this on contract", no "scope and a price", no availability pitch, no CV. Trust is built through the conversation, not the opener.

The first email has exactly one job: **get a reply.** Nothing else. If the only thing in it is their problem and a genuinely useful hand, they reply, and the reply is the start of the relationship.

### What the first email contains

- Their problem, stated plainly, with the evidence.
- The fix, in one or two lines. Give it away. It costs nothing and it proves competence.
- An offer of something free and specific: the full inventory, a re-test after the fix, the writeup. Something they'd want.
- Your name and where you're from, in one clause. Nothing more.

### What it never contains

- Money, rates, "contract", "freelance", "scope", "price", "available for work".
- Any hint that the help is conditional on hiring.
- Any hint of a deadline, or that others could find this.

### When money enters the conversation

Only when one of these happens:

1. They ask what else you can do, or ask about your rates.
2. They say the fix is bigger than they can handle.
3. They reply twice and the second reply is warm.
4. You've delivered something real and they thanked you for it.

Then it's one line, offered as an option, never as a condition: *"If it's useful I can take the same pass over the rest of it, one week, fixed scope."* And then stop talking and let them answer.

### Recovery note — Minicor, 2026-11-27

The Minicor email that went out ended with "I can send a scope and a price". Too early. Do not repeat that line anywhere else, and do not re-pitch them.

From here on that thread is help-only. The 7-day follow-up is one question about whether they received it. If they reply, help them close it at no charge, and only answer the money question if they raise it themselves.

## Sending

Subrat's instruction, 2026-11-27: **I send the emails.** When a batch is approved, I send it myself through the Gmail API and report the message ID. I don't hand it back to him to send.

- Never send a batch he hasn't approved.
- Never send a claim I haven't verified on the live site.
- Log every send with the Gmail message id, then set the follow-up date.

## Hard rules

- Never claim a defect I have not personally seen. If a claim can't be verified, the email doesn't mention it.
- Never ask for money in a first email. See *Positioning* above.
- Never state "3 years of experience". Say roughly two, or say nothing and lead with the work.
- No "I hope this finds you well", no skill lists, no "would you be open to a call".
- One ask per email, and it is a low-friction one.
- Marketplaces (Upwork, Freelancer, Fiverr) are bid-on, not emailed. Pulling client emails off those platforms breaks their terms.
- Cap at 10/day from the personal Gmail. Above that, use a separate domain.

## Sources that work

| Source | What it gives | Notes |
|---|---|---|
| HN "Who is hiring" / "Freelancer? Seeking freelancer?" | companies posting real needs, many with emails | monthly threads, US-heavy |
| HN Launch HN / Show HN | early startups, live product, founder reachable | best for defect-led emails |
| Company contact / pricing / docs pages | hello@, founders@, team@ | verify the mail domain matches the site |
| GitHub commit history | real engineer emails at small startups | highest effort, best signal |
| Indian agencies and studios | subcontract backend work | fastest first payment |
| Wellfound, Cutshort, Instahyre | contract roles, India-eligible | application, not email |

## Log

| Date | Company | Contact | Hook | Outcome |
|---|---|---|---|---|
| 2026-11-27 | Minicor | connect@minicor.com | Next.js source maps exposed in prod; `/health` disclosure; missing security headers on `llms.` | **sent** — msg `1a21949d5d66b58b`, no reply yet. Follow up 2026-12-04 |
