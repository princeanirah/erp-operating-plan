# How the plan works

The reasoning behind the [ERP operating plan](README.md), for anyone who wants the detail. Larkmoor Kitchen Co. is a made-up company. The process is the real one.

## What I found

Microsoft ships four new F&O versions in 2027. Each one comes in two windows, a first and a second, about four weeks apart. You take the update once, in the window you pick. **In 2027, both windows of all four updates open within two business days of a month-end**, right when finance is closing the books. And they open on Fridays and Sundays, when the fewest people are around to notice a problem.

So this plan doesn't wait for them. We install each update ourselves first, on a date finance agreed to. Microsoft's second window stays in place as the safety net.

<picture>
  <source media="(max-width: 560px)" srcset="images/the-year-phone.png">
  <source media="(max-width: 1000px)" srcset="images/the-year.png">
  <img src="images/calendar.png" alt="Every day of 2027: closes in gray, testing in pale yellow, Microsoft updates in yellow, our code pushes in black, and quality updates and fix windows as outlines.">
</picture>

## Four kinds of change

| Change, and when | What goes in |
| --- | --- |
| **Microsoft F&O update**<br>Second Wednesday, twice a year | Microsoft's new version of F&O |
| **Quality update**<br>UAT on the third Saturday, production the Thursday after | Microsoft's bug fixes for F&O |
| **Fix window**<br>Second Friday, only if needed | Small, urgent fixes of our own, in F&O or CE |
| **Our code push**<br>Third Wednesday | X++ code for F&O, solutions for CE, integrations and new setup |

If a close gets in the way, a big change moves to the Saturday after it. That happens twice in 2027, on July 24 and September 18.

## F&O and CE follow different rules

F&O lets you pick the night and pause an update. CE doesn't. It gets two big updates a year, in April and October, and nobody can postpone them. So the plan builds around those weekends, and sales and service test each one three to four weeks ahead.

Our own code goes into both systems on the same nights. When a change touches both, we pause dual-write, put in F&O and then CE, and turn dual-write back on before morning.

| The question | F&O, then CE |
| --- | --- |
| **Who works in it** | **F&O:** Finance, purchasing, the plant and the warehouse<br>**CE:** Sales and customer service |
| **Microsoft's big updates** | **F&O:** Four a year. We pick the night<br>**CE:** Two a year, in April and October. Microsoft picks the weekend |
| **Can we pause one?** | **F&O:** Yes, one at a time. We have to take at least two a year<br>**CE:** No |
| **Microsoft's small updates** | **F&O:** Quality updates: we take ours monthly, and Microsoft sends its own every two weeks<br>**CE:** Every week. We set the hours, not the week |
| **What our own code is** | **F&O:** An X++ package, through Lifecycle Services (LCS)<br>**CE:** A solution, through Power Platform |
| **When our own code goes in** | **F&O:** Second Friday for fixes, third Wednesday for code pushes<br>**CE:** The same nights as F&O |

## Decisions worth explaining

**Midweek, not weekends.** Larkmoor used to make its changes on Saturdays, to stay out of everyone's way. Then a job failed over a weekend and nobody knew until Monday. Now the work happens Tuesday night, and on Wednesday morning our team, our vendors and the Microsoft partner are all in.

**Take two F&O updates and pause two.** Microsoft ships four a year, requires at least two, and never allows two pauses in a row. So we take one and pause one, and we do the full round of testing twice a year. Every version we stay on is still supported when we leave it.

**Nothing goes into production that hasn't been tested in UAT.** Quality updates go into UAT on the third Saturday. People use it for the week, it goes into production on Thursday night, and we have all of Friday to watch it. The natural day would be the last Thursday of the month, but in 2027 that day falls in a freeze ten months out of twelve. So most months it goes in a week earlier.

**Stay ahead of the updates Microsoft pushes.** Every two weeks Microsoft sends a quality update that nobody can pause. If we already have that build or a newer one, it skips us.

| Into production | Why that Thursday |
| --- | --- |
| **Jan 21**<br>UAT Jan 16 | A week early. The last Thursday, Jan 28, is in a close |
| **Mar 25**<br>UAT Mar 20 | Last Thursday of the month |
| **Apr 22**<br>UAT Apr 17 | A week early. The last Thursday, Apr 29, is in a close |
| **May 20**<br>UAT May 15 | A week early. The last Thursday, May 27, is in a close |
| **Aug 26**<br>UAT Aug 21 | Last Thursday of the month |
| **Sep 23**<br>UAT Sep 18 | A week early. The last Thursday, Sep 30, is in a close |
| **Oct 21**<br>UAT Oct 16 | A week early. The last Thursday, Oct 28, is in a close |

**Know your region.** Microsoft sends each quality update region by region. In July 2026, Canada had it in production two weeks before Central US. Larkmoor is in Central US, so it can see the update coming. Of the eleven Microsoft has planned for its version from February to July, seven should skip Larkmoor and four should arrive. Three of those four fall in a close.

**How tight you are decides how often you take one.** Larkmoor takes its own every month, because a bad day costs it retailer fines. A company with less custom code can take one every three months, or let Microsoft's schedule do the work. UAT still comes first.

| Where your system is hosted | July 2026 |
| --- | --- |
| Test systems signed up to go first, in any region | UAT: Jul 1 to 4<br>Production: none |
| Canada, France Central, India Central, Norway East, Switzerland West | UAT: Jul 6 to 9<br>Production: Jul 11 and 12 |
| UK South, Australia, Japan East, Southeast Asia, South Africa North and five more | UAT: Jul 6 to 9<br>Production: Jul 11 and 12 |
| East US, North Europe, UK West, Brazil South, East Asia and two more | UAT: Jul 13 to 16<br>Production: Jul 18 and 19 |
| Central US, West US, West Europe (**Larkmoor**) | UAT: Jul 20 to 23<br>Production: Jul 25 and 26 |
| US government and China | UAT: Jul 20 to 23<br>Production: Jul 25 and 26 |

- **Tight.** A surprise costs real money. Lots of custom code, retailer fines, auditors. Take your own every month, on your own dates. Test it for five days. This is Larkmoor.
- **In between.** Some custom code. A bad day is annoying, but nobody gets fined. Take your own every three months. Let Microsoft's come in between, on a weekday you pick.
- **Relaxed.** Close to the standard setup, and few connections to other systems. Let Microsoft's schedule do the work. Someone watches it and tests in UAT before production.

**Test the same list every time.** A new F&O version gets all 38 tests. A quality update gets a short list of 16, about three and a half hours for eight people. The people who do the job run the tests, not IT.

| Area | How many tests |
| --- | --- |
| **Finance**<br>Invoices, payments and journals hit the right accounts | 8 tests<br>4 on the short list |
| **Orders**<br>An order goes from price to invoice with nothing typed twice | 4 tests<br>2 on the short list |
| **EDI**<br>A retailer's order comes in, and three documents go back | 4 tests<br>3 on the short list |
| **Buying and planning**<br>Purchase orders get approved, and planning finishes on time | 3 tests<br>Not on the short list |
| **Plant**<br>A production order starts, finishes and posts its cost | 2 tests<br>Not on the short list |
| **Warehouse**<br>Pick, pack, ship. The label prints | 3 tests<br>2 on the short list |
| **CE and dual-write**<br>Customers, orders and cases match on both sides | 5 tests<br>2 on the short list |
| **Security**<br>People see their own screens and nothing extra | 3 tests<br>1 on the short list |
| **Behind the scenes**<br>Overnight jobs, printing, add-ons and our own code | 6 tests<br>2 on the short list |
| **All together** | **38 tests**, 10 hours<br>**16 on the short list**, 3.5 hours |

An F&O update gets all of them. A quality update gets the short list. A CE update gets 10 tests, about 3 hours: 5 on CE and dual-write, 2 on security and 3 on overnight jobs, printing and add-ons.

**Test before the close, not during it.** The people who test an update are the people who close the books. The summer update is tested in June, then waits for year-end to finish.

**One thing at a time.** A Microsoft update never goes in on the same night as our own code. If something breaks, we already know which one did it.

**Decide two days before.** A Microsoft update can't be rolled back once it is in. Thirteen checks get a yes and a name. One no, and we wait.

**The fiscal year matters in three places.** The change plan follows the calendar year. Finance's year starts July 1, and that decides when we stay out of the way, when next year's budget is due, and when the test system gets a fresh copy of production.

- **Quiet weeks: June 16 to July 19.** Finance closes its year on June 30. The first change after it is Microsoft's F&O update on Saturday, July 24.
- **Next year's budget: ready before July 1.** The first draft goes to the CFO on March 19, each department confirms its licenses on April 16, and the CFO approves the number on May 21.
- **Fresh test data: January 14, June 8 and July 27.** We copy production into UAT, F&O and CE together, so people test on real, finished numbers.

**The score applies to everyone.** The CFO asked for a daily cash page and got May. The controller's close checklist scored higher and needed the same person, so it went first. Both got the reason in one sentence.

| What they asked for | The answer |
| --- | --- |
| **Second approval when a vendor's bank details change**<br>Finance controller<br>Must do | **Mar 17.** Standard approval steps cover it. Live before the auditors' deadline of March 31. |
| **New field on ship notices for one retailer**<br>Retail sales manager<br>Must do | **May 19.** Live 13 days before the retailer starts charging for notices without it. |
| **Know when a purchase order is late**<br>Purchasing lead<br>Score 14 | **Feb 17.** A standard alert emails the buyer the morning after the date passes. |
| **Reprint a pallet label from the handheld**<br>Warehouse lead<br>Score 13 | **Feb 17.** The handheld already has this. We only have to turn it on. |
| **Record why parts are scrapped**<br>Plant manager<br>Score 8 | **Feb 17.** Six reasons to start with. Give people thirty and they pick the first one. |
| **Close checklist inside the ERP**<br>Finance controller<br>Score 7 | **Apr 21.** Live after the March quarter close, with two month-ends to practice on before year-end. |
| **See the cash position every morning**<br>Chief financial officer<br>Score 6.5 | **May 19.** The close checklist scored higher and needs the same person, so it goes first. |
| **Load the payroll journal from a file**<br>Payroll manager<br>Score 6.5 | **Feb 17.** You upload the file, and the controller still approves the journal. |
| **Six new item details for the website**<br>Marketing manager<br>Score 6 | **Mar 17.** The web team owns keeping them up to date. |
| **Release the credit hold when a payment posts**<br>Credit manager<br>Score 5.7 | **Feb 17.** We release the hold when the payment clears, not when it is entered. |
| **Stop approving invoices that are a few cents off**<br>Accounts payable lead<br>Score 5.5 | **Mar 17.** We allow a small price difference. You pick the limit with the controller. |
| **Remove three old customizations nobody uses**<br>ERP team<br>Score 4 | **Mar 17.** Two in F&O and one in CE. Each one gone makes the next update cheaper to test. |
| **Show the tracking number on the sales order**<br>Customer service lead<br>Score 3.3 | **Later.** Worth doing, but our developers don't have 48 hours free before year-end. |
| **A special price rounding rule for one customer**<br>Regional sales manager<br>Score 1.2 | **No.** We can type those prices into a price list in five minutes a month. |
| **Make the order screen look like the old system**<br>Customer service lead<br>Score 0.5 | **No.** 160 hours, tested again at every update. We save a personal view for each of you instead. |

**Put the miss in the first paragraph.** The sample report opens with the target we missed and what we did about it. Leaders find out either way. It is better coming from us.

| How the system did | February |
| --- | --- |
| **ERP up during business hours**<br>36 minutes lost on February 9, when an overnight job ran long. | **99.8%**<br>Target 99.5% |
| **Orders and invoices that needed no hands**<br>One expired certificate. | **98.1%**<br>Target 98.5%, missed |
| **Support requests answered on time**<br>Fifteen late, most of them in the update week. | **92.9%**<br>Target 90% |
| **Books closed on business day**<br>Same as January. | **5**<br>Target 5 |
| **Changes that needed an urgent fix**<br>One update, one code push. The fix window on February 12 went unused. | **0**<br>Target 0 |

[See the whole report](03-monthly-report/monthly_report_sample.pdf) (PDF, best on a computer)

## If your ERP isn't Dynamics F&O

The dates and the tools change. The way you run the year doesn't. I put the 2027 schedules for SAP S/4HANA Cloud Public Edition and Oracle Fusion on the same calendar to see what would happen:

- **SAP** picks the dates. Both production weekends, in February and August, are clear of a close. The July test system arrives in the middle of year-end.
- **Oracle** sends test systems their update on the first Friday, which is always during a close. On a January, April, July and October schedule, three of the four production dates are clear.
- **Business Central** lets you pick any night in a five-month window, so the second Wednesday still works.

| ERP | Big updates, and small fixes |
| --- | --- |
| **Dynamics 365 F&O** | **Big:** four a year, take at least two. We pick the date.<br>**Small:** every two weeks. We take ours monthly. |
| **Business Central** | **Big:** two a year, April and October. We pick any night in a five-month window.<br>**Small:** every month that has no big one. |
| **SAP S/4HANA Cloud** | **Big:** two a year, February and August. SAP picks. Production follows the test system by four weeks.<br>**Small:** every month. Test one week, production the next. |
| **Oracle Fusion** | **Big:** four a year, all required. Oracle picks, and you choose which months. Production follows the test system by two weeks.<br>**Small:** every month, and optional for most companies. |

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
