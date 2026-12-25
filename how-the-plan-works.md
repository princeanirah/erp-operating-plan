# How the plan works

The reasoning behind the [ERP operating plan](README.md), for anyone who wants the detail. Larkmoor Kitchen Co. is a made-up company. The process is the real one.

## What I found

Microsoft ships four new F&O versions in 2027. Each one comes in two windows, a first and a second, about four weeks apart. You take the update once, in the window you pick. **In 2027, both windows of all four updates open within two business days of a month-end**, right when finance is closing the books. And they open on Fridays and Sundays, when the fewest people are around to notice a problem.

So this plan doesn't wait for them. We install each update ourselves first, on a date finance agreed to. Microsoft's second window stays in place as the safety net.

![Every day of 2027: closes in gray, testing in pale yellow, Microsoft updates in yellow, our code pushes in black, and quality updates and fix windows as outlines.](images/calendar.png)

## Four kinds of change

| Change | When | What goes in |
|---|---|---|
| Microsoft F&O update | Second Wednesday, twice a year | Microsoft's new version of F&O |
| Quality update | UAT on the third Saturday, production the Thursday after | Microsoft's bug fixes for F&O |
| Fix window | Second Friday, only if needed | Small, urgent fixes of our own, in F&O or CE |
| Our code push | Third Wednesday | X++ code for F&O, solutions for CE, integrations and new setup |

If a close gets in the way, a big change moves to the Saturday after it. That happens twice in 2027, on July 24 and September 18.

## F&O and CE follow different rules

F&O lets you pick the night and pause an update. CE doesn't. It gets two big updates a year, in April and October, and nobody can postpone them. So the plan builds around those weekends, and sales and service test each one three to four weeks ahead.

Our own code goes into both systems on the same nights. When a change touches both, we pause dual-write, put in F&O and then CE, and turn dual-write back on before morning.

![F&O and CE compared: who works in each, how updates arrive, what can be paused, and how our own code goes in.](images/fo-and-ce.png)

## Decisions worth explaining

**Midweek, not weekends.** Larkmoor used to make its changes on Saturdays, to stay out of everyone's way. Then a job failed over a weekend and nobody knew until Monday. Now the work happens Tuesday night, and on Wednesday morning our team, our vendors and the Microsoft partner are all in.

**Take two F&O updates and pause two.** Microsoft ships four a year, requires at least two, and never allows two pauses in a row. So we take one and pause one, and we do the full round of testing twice a year. Every version we stay on is still supported when we leave it.

**Nothing goes into production that hasn't been tested in UAT.** Quality updates go into UAT on the third Saturday. People use it for the week, it goes into production on Thursday night, and we have all of Friday to watch it. The natural day would be the last Thursday of the month, but in 2027 that day falls in a freeze ten months out of twelve. So most months it goes in a week earlier.

**Stay ahead of the updates Microsoft pushes.** Every two weeks Microsoft sends a quality update that nobody can pause. If we already have that build or a newer one, it skips us.

![Seven quality updates in 2027, with the UAT date, the production date and the reason for each.](images/quality-updates.png)

**Know your region.** Microsoft sends each quality update region by region. In July 2026, Canada had it in production two weeks before Central US. Larkmoor is in Central US, so it can see the update coming. Of the eleven Microsoft has planned for its version from February to July, seven should skip Larkmoor and four should arrive. Three of those four fall in a close.

**How tight you are decides how often you take one.** Larkmoor takes its own every month, because a bad day costs it retailer fines. A company with less custom code can take one every three months, or let Microsoft's schedule do the work. UAT still comes first.

![Which region gets a quality update in which week, and three ways to handle it.](images/regions.png)

**Test the same list every time.** A new F&O version gets all 38 tests. A quality update gets a short list of 16, about three and a half hours for eight people. The people who do the job run the tests, not IT.

![The test list by area, with how many tests each kind of change needs.](images/what-we-test.png)

**Test before the close, not during it.** The people who test an update are the people who close the books. The summer update is tested in June, then waits for year-end to finish.

**One thing at a time.** A Microsoft update never goes in on the same night as our own code. If something breaks, we already know which one did it.

**Decide two days before.** A Microsoft update can't be rolled back once it is in. Thirteen checks get a yes and a name. One no, and we wait.

**The fiscal year matters in three places.** The change plan follows the calendar year. Finance's year starts July 1, and that decides when we stay out of the way, when next year's budget is due, and when the test system gets a fresh copy of production.

![Quiet weeks, next year's budget and fresh test data, with the dates for each.](images/fiscal-year.png)

**The score applies to everyone.** The CFO asked for a daily cash page and got May. The controller's close checklist scored higher and needed the same person, so it went first. Both got the reason in one sentence.

![Fifteen requests in order, with the score, the date and the answer each person got.](images/requests.png)

**Put the miss in the first paragraph.** The sample report opens with the target we missed and what we did about it. Leaders find out either way. It is better coming from us.

![One-page monthly report for the CFO, CIO and operations lead.](images/monthly-report.png)

## If your ERP isn't Dynamics F&O

The dates and the tools change. The way you run the year doesn't. I put the 2027 schedules for SAP S/4HANA Cloud Public Edition and Oracle Fusion on the same calendar to see what would happen:

- **SAP** picks the dates. Both production weekends, in February and August, are clear of a close. The July test system arrives in the middle of year-end.
- **Oracle** sends test systems their update on the first Friday, which is always during a close. On a January, April, July and October schedule, three of the four production dates are clear.
- **Business Central** lets you pick any night in a five-month window, so the second Wednesday still works.

![F&O, Business Central, SAP and Oracle compared: big updates, who picks the date, small fixes, and how each one fits this calendar.](images/other-erps.png)

I wrote this from the F&O side. The other columns come from each vendor's own schedule.

## Before you use this at a real company

- Microsoft marks its dates as subject to change. Check them every month, and check the date Lifecycle Services shows for your own environment.
- Finance sets the length of the freeze, not IT. Mine starts two business days before month-end and ends on business day 5. Quarters and year-end run longer.
- Ask when the fiscal year ends. Many companies close in December. If yours does, change one cell and the freezes move.
- The test times are my estimates. Time your own.
- The 2027 CE dates are my estimate. Microsoft had not published them on December 25, 2026, so I used the same weekends North America got in 2026. Your real dates arrive in the Message Center.
- CE's early access switch, which lets you test an update ahead of time, was being rebuilt when I wrote this. Check that it is back before you count on it.
- F&O code goes through Lifecycle Services here. Larkmoor moves two test environments to the Power Platform admin center in 2027 and moves UAT and production last. Microsoft says to keep at least one sandbox in Lifecycle Services until production is ready to move, because that is where production updates are promoted from.
- The budget and the five targets are made up. Yours come from your own company's goals. The $250 an hour is what Microsoft partners commonly charge, so check it against your own contract.
- The scoring weights and the $55 an hour are assumptions. Agree on them with finance before anyone sees a score.

## Sources

Microsoft Learn, read on December 24 and 25, 2026:
- [Service update availability](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/get-started/public-preview-releases)
- [One Version service updates FAQ](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/get-started/one-version)
- [Configure service updates](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/lifecycle-services/configure-service-updates)
- [Proactive quality updates FAQ](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/get-started/quality-updates-faq)
- [Release schedule for proactive quality updates](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/get-started/quality-updates-schedule)
- [Move environments from Lifecycle Services to the Power Platform admin center](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/lifecycle-services/migrate-lifecycle-services-environments-power-platform-admin-center)
- [CE: general availability deployment](https://learn.microsoft.com/en-us/power-platform/admin/general-availability-deployment)
- [CE: release channels](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/channel-overview)
- [CE: early access](https://learn.microsoft.com/en-us/power-platform/admin/opt-in-early-access-updates)
- [Pause dual-write for maintenance](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/dual-write/pause-for-maintenance)
- [Business Central: how updates roll out](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/administration/update-rollout-timeline)

Other vendors, read on December 25, 2026:
- [Oracle Fusion: planning an environment family](https://docs.oracle.com/en-us/iaas/Content/fusion-applications/plan-environment-family.htm)
- [SAP S/4HANA Cloud Public Edition: upgrade and maintenance schedule (PDF)](https://d.dam.sap.com/x/qgSFemF/S4HANA_3SL_Maintenance_Schedule_for_Customer_Communication_2026Q34_2027Q12_2026_09_24.pdf?rc=19&inline=true)
