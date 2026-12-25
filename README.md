# ERP operating plan 2027

How do you keep changing an ERP all year without getting in the way of the people closing the books?

This is what it takes to run Dynamics 365 Finance & Operations (F&O) and customer engagement (CE), year after year.

Larkmoor Kitchen Co. makes pots and pans, packs them, and ships them to big retailers.

## What changes, and when

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-year-phone.png">
  <img src="images/the-year.png" alt="Nine big changes in 2027. Microsoft updates on February 10 and July 24. Our own code on February 17, March 17, April 21, May 19, August 18, September 18 and October 20.">
</picture>

Nine big changes, none during a close. Monthly bug fixes go in between.

## The problem

Microsoft ships four new F&O versions in 2027, each with a first and a second window. Both windows of all four open within two business days of a month-end, right when finance is closing the books.

So we pick our own dates with finance. We take two updates and pause two. Nothing goes into production until people have tested it in UAT, and nothing planned goes in during a close.

## What we want from the year

| What we want | Now, and the target |
| --- | --- |
| **Fewer hours down**<br>Test in UAT first, and stay out of the close. | 41 hours now<br>**16 or less** |
| **Fewer environments**<br>If nobody uses it, it goes. | 7 now<br>**4** |
| **Start leaving LCS**<br>The test system in June, the project sandbox in October. | 0 moved now<br>**2 moved** |
| **Do more ourselves**<br>Own Project Operations in-house, using our own team. | $120,000 now<br>**$90,000** |
| **One AI helper that pays off**<br>Keep it only if it saves 20 hours a month. | None now<br>**1 in use** |

In December we score all five, and hitting three or four is a good year.

## Who runs it

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-team-phone.png">
  <img src="images/the-team.png" alt="An ERP manager, an ERP administrator, two developers, an EDI specialist and a security analyst in-house, with a Microsoft partner and a licensing company outside.">
</picture>

Five people in-house, two companies outside, and a manager who answers for all of it. Without salaries, it costs $840,200 a year. [ERP budget and partners](https://github.com/princeanirah/erp-budget-and-partners) shows where that goes.

## If you want the detail

These read on any screen:

| Page | The question it answers |
|---|---|
| [How the plan works](how-the-plan-works.md) | Why is it set up this way? Other ERPs and sources are here too |
| [Roadmap, support and the first 90 days](roadmap-support-90-days.md) | What is coming, what happens when it breaks, and how does a new manager start? |
| [Our own code](our-own-code.md) | What did we build ourselves, and do we still need it? |
| [Three years](three-years.md) | What did this look like in 2025 and 2026, before there was a plan? |

These are best on a computer:

| File | The question it answers |
|---|---|
| [The plan on two pages](erp-2027-on-two-pages.pdf) (PDF) | What does the whole year look like, ready to print? |
| [The full plan, 16 pages](erp-operating-plan-2027.pdf) (PDF) | How does each part work? |
| [Change calendar](01-change-calendar) (Excel) | When can the ERP change, and when is it left alone? |
| [Requests](02-requests) (Excel) | Everyone wants their change first. Who goes first, and why? |
| [Monthly report](03-monthly-report) (PDF and Excel) | What does the CFO need to know, on one page? |
| [Test list and sign-off](04-testing) (Excel) | What do we test, and can it go in? |

This is a sample plan, built from 5+ years of running Dynamics 365. Larkmoor Kitchen Co., its people and its numbers are made up. The process is the real one, and Microsoft's F&O dates are the ones it publishes for 2027.

## Who did what

I decide what gets built, I test it, and I stand behind it. AI tools like Claude help me draft scripts and documents. The decisions and the troubleshooting are mine.

Prince Anirah
