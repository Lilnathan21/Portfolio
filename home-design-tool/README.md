# Showing homeowners their own house with new siding, windows and doors

**Live tool:** https://revampedexteriors.com/#Design  
**Role:** Designed and built by Nathan Hansen, using Claude Code as the coding partner  
**Built:** 18-31 August 2026  
**Tools:** TypeScript, React, Vercel, Carrd, Google Gemini API, Resend (email)

## In short

Revamped Exteriors is a two-person exterior remodeling company in southeastern Wisconsin. I built a design tool for its website. A homeowner picks real products and colors, uploads a photo of their house, and sees an AI-edited version with those products on it. They can then request an estimate, and the full design goes to the business by email.

The hard part wasn't getting AI to change a house. It was getting it to change **only** what the customer asked for.

## The problem

New siding or windows cost thousands of dollars, and homeowners usually choose from small samples and brochures. It's hard to picture the result on your own home.

The business has a problem too. A basic contact form says "I'm interested in siding" and little else, so the first conversation starts from zero.

## What I built

1. **Choose products.** Siding, windows, doors, soffit and fascia, from six manufacturers: Mastic, LP SmartSide, ProVia, Marvin, Andersen and Ply Gem.
2. **See a live drawing** of a house update as choices are made.
3. **Upload a photo** and get an AI-edited version of that same house.
4. **Request an estimate.** The business receives the products, colors, locations and pictures in one email.

The tool sits inside the company's existing website, isolated so that neither one can break the other's styling.

## The hard part: teaching the AI to leave things alone

I tested on real house photos and fixed what went wrong.

| What went wrong | Why | What fixed it |
|---|---|---|
| Asked to re-side one gable, the AI covered the brick and stone too | The instruction said "every wall of the house," and the AI obeyed | Ask the customer where the siding goes, and whether it should cover brick or stone |
| A peaked entry roof came back flat, with a different front door | The door was on the "don't change" list, but the entrance around it was being redrawn | Protect the whole entrance as one unit |
| A soffit and fascia job also changed the siding and window trim | A long list of exceptions at the bottom was being ignored | State the scope first: "THIS JOB REPLACES ONLY the soffit and the fascia" |
| New fascia appeared on only one side of a gable | An earlier fix told the AI that changing too little was acceptable | Make "change all of it" and "change nothing else" equal rules |

**The main lesson: say what the job is, not only what it isn't.** Adding more exceptions kept failing. One clear sentence at the top worked.

The fourth problem came from a line I had added to solve an earlier one. Fixing one AI behavior can create another, so I kept re-testing on real photos after making changes.

## Other decisions that mattered

- **Color codes as well as color names.** An image model doesn't know a manufacturer's name for a color, so the instruction includes an approximate color code too. Results are labeled as approximations, not exact matches.
- **No made-up product facts.** If a manufacturer doesn't publish a detail, the catalog leaves it blank.
- **An AI failure never costs a lead.** If the picture fails, the customer can continue to the estimate form.
- **Costs are limited.** Each image cost about $0.07 when built. There are limits per visitor and per day, with a prepaid balance as the hard stop.
- **The AI key stays on the server,** where visitors can't see it.

## Where it stands

- Live on the company website, with AI previews switched on (checked 23 Dec 2026).
- The first full test on the live site returned an edited photo in about 10 seconds.
- A real estimate request was delivered from start to finish in testing.

## What I'd improve next

- **Test the AI more rigorously.** Most checks were one run per photo, and AI results vary. In one test, a small round window disappeared from a photo where it had survived before. I'd run a fixed set of photos several times each and score them.
- **Add automated tests** so a change can't quietly break something that worked.

## How I worked

I built this with Claude Code, which wrote most of the code. I set the goals, chose the products, tested the tool on real photos, and judged whether each result was right.

I also connected the services that make it work together:

- **Google's Gemini API to Vercel.** I set up the API key and billing with Google, then stored the key in Vercel. When a homeowner uploads a photo, a small program on Vercel sends it to Gemini and returns the edited picture.
- **Vercel to Carrd.** The company website is built on Carrd, a simple website builder that can't run a tool like this by itself. I hosted the tool on Vercel and embedded it in the Carrd page with a short piece of code, so visitors use it without leaving the site.
