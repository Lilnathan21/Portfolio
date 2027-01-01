# I built an app that tells store owners what to reorder before they run out

**Role:** Designed and built by Nathan Hansen, using Claude Code as the coding partner  
**Built:** December 28, 2026 to January 1, 2027  
**Tools:** TypeScript, Next.js, PostgreSQL  
**Case study with pictures:** https://lilnathan21.github.io/Portfolio/RetailInventoryApp/  
**Sample store to click through:** https://lilnathan21.github.io/Portfolio/RetailInventoryApp/sample.html

The code is private for now.

![The dashboard, with an invented store's records](dashboard.webp)

## In short

Many small stores keep track of stock with a clipboard, a spreadsheet or memory. With StockPilot, staff scan what comes in and goes out, and the owner sees what's out, what's low, and what's already on the way.

- **Reordering:** at or under its minimum, a product moves to the order list with a suggested amount. Once ordered, it shows a due date, so nobody orders it twice.
- **History:** each change keeps the person, the time, the place, and the count before and after. Entries can't be edited or deleted.
- **Reports:** ten of them, each downloadable as a spreadsheet file or a PDF.
- **Staff access:** owners, managers and employees have their own sign-ins, and supplier costs stay hidden from employees.

All counts, prices and suppliers in the pictures and the sample are invented.

## The hard part: a camera with nothing to read

| What went wrong | Why | What fixed it |
|---|---|---|
| In an early build, the camera opened but never read a code | The screen started it twice, and the two shared one video and stopped each other | Start the camera once, and only after the screen has settled |
| The iPhone refused to open the camera | Most likely the test address, whose certificate the phone didn't trust | Use a trusted address, and offer a photo of the barcode as a backup |
| The camera flashed on, then shut off | The scanning package crashed on the first picture without a barcode in it | Replace that part, so a picture with no barcode is skipped |
| Nothing said what had happened | The package closed the camera without reporting an error | Say why the camera stopped, and offer to try again |

**The main lesson: nothing to read isn't an error.** The earlier checks always had a barcode in view, so they never saw the second before you aim.

## Checking that the tests would notice

Three protections were switched off, one at a time, in a copy of the app that had 27 tests:

| Switched off | Tests that failed |
|---|---|
| Keeping each store's records separate | 19 of 27 |
| Checking what an employee may do | 3 of 27 |
| Letting only one person change a count at a time | 2 of 27 |

**What this doesn't prove:** tests only catch what they look for. The ones in place passed while the camera was failing on my phone.

## How I worked

I built this with Claude Code, which wrote the code. I set out what the app should do, and asked for low items to show whether they're already on order. I tested the scanner on my own phone and reported what failed. I also compared three designs, then chose the layout and the color blocks for stock levels.

## Where it stands

- A working build, tested with an invented store's records. It isn't online, and no store uses it yet.
- Live camera scanning worked on my iPhone on January 1, 2027.
- 56 automated tests check it.
- A register can send its sales to the app, but no register brand is connected yet.

The code is private for now, but I'm happy to walk through how it works: [message me on LinkedIn](https://www.linkedin.com/in/nathan-hansen-a915b0295/).
