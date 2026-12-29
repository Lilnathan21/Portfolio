# I built an app that turns dump truck tickets into organized books

**Role:** Designed and built by Nathan Hansen, using Claude Code as the coding partner  
**Built:** December 23 to 28, 2026  
**Tools:** TypeScript, Next.js, PostgreSQL, Claude API, Render, Neon  
**Case study with pictures:** https://lilnathan21.github.io/Portfolio/dump-truck-ticket-app/

The code is private while the app is being tested.

![The review screen, with an invented ticket beside the completed form](review-ticket.webp)

## In short

Dump truck companies run on paper tickets, many written in pencil. This app reads a photo of one with AI, fills in the record, and asks a person to check anything it isn't sure of. From there it tracks:

- **Revenue:** approved tickets add up by job, truck, driver or customer, using each job's rate.
- **Expenses:** fuel, tires, repairs, insurance and more in 16 categories, with receipts, and a warning when one is missing.
- **Compliance documents:** licenses, medical certificates, registrations, inspections, permits and insurance, with reminders 30, 14 and 7 days before one expires, and again on the day.

It organizes records for an accountant and reminds people of dates. It doesn't replace a tax professional or guarantee that a company meets every regulation.

All names and numbers in the pictures are invented.

## The hard part: five pencil marks

| What went wrong | Why | What fixed it |
|---|---|---|
| The number of loads was left blank | The instructions never mentioned tally marks | Explain how drivers count, and where to look |
| Five loads were read as 5, 6, 9 or 10 | Strokes were hard to make out, and faint smudges were counted too | A crossed group is always exactly five, and pale marks don't count |
| 2:45 was read as 2:40, and 7.75 hours as 7.15 | The AI didn't use the other numbers on the ticket to check its reading | Check that start, end and total agree, and look again if they don't |
| The driver's name was often misspelled | Handwritten names are hard, and the AI doesn't know who works there | The app suggests the closest name on the driver list and asks |

## What changed after the fixes

Three real tickets, scanned three times each, before and after:

| Value | Before | After |
|---|---|---|
| Loads, from tally marks | 0 of 9 | 9 of 9 |
| Total hours | 5 of 9 | 9 of 9 |
| End time | 6 of 9 | 9 of 9 |
| Start time | 8 of 9 | 9 of 9 |
| Driver's name | 3 of 9 | 4 of 9 |
| Ticket, job and truck numbers, location, date | 9 of 9 | 9 of 9 |

**What this doesn't prove:** all three tickets used the same form, and I tuned the fixes on them. Tickets from other companies are the next test.

**The main lesson: a wrong answer you can see beats a blank you can't.** For each value, the AI also has to say how sure it is and why, and a person checks anything uncertain.

## How I worked

I built this with Claude Code, which wrote most of the code. I decided what the app should do, supplied real tickets to test it on, settled how the work should be billed in the records, and chose the AI model. I also set up the accounts and services that run it.

## Where it stands

- Online in private testing since December 28, 2026.
- The first outside tester is being set up, so there are no results from daily use yet.

The code is private while it's being tested, but I'm happy to walk through how it works: [message me on LinkedIn](https://www.linkedin.com/in/nathan-hansen-a915b0295/).
