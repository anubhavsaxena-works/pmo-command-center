# PMO Command Center

A one-file program management office (PMO) view for a portfolio of 8 programs. It shows which programs are on track, which are slipping, and which risks need a decision, without anyone updating a status by hand.

![Portfolio dashboard](images/dashboard.png)

## The problem it solves
Program status reports are usually opinions typed into a slide. This workbook derives status from three facts a PMO can verify: % complete, time elapsed and budget spent.

## What it does
- **Program register:** owner, sponsor, dates, budget, actual spend, % complete.
- **Auto RAG status:** Schedule Performance Index (SPI) = % complete / % time elapsed. Red if SPI < 0.80 or budget burn runs 15+ points ahead of progress. Amber if SPI < 0.95 or burn is 5+ points ahead. Otherwise Green.
- **Milestone tracker:** status (Done on time, Done late, Overdue, Upcoming) calculated from dates and a single "As-of" date.
- **RAID log:** risks, assumptions, issues, dependencies, scored as probability x impact, with dropdowns and validation.
- **Dashboard:** KPI tiles, RAG summary, top 5 open risks, and two charts. Everything is formula-driven.

## How to use
1. Open `PMO_Command_Center.xlsx`.
2. Set the **As-of date** on the Projects sheet. All status fields update.
3. Edit blue cells only. Black cells are formulas.
4. Replace the sample rows with your own programs.

## Skills shown
Program governance, RAG logic, risk scoring, status reporting, Excel (SUMPRODUCT, INDEX/MATCH, COUNTIFS, conditional formatting, data validation, charts).

## Notes
- All programs, people and numbers are **fictional sample data**. Amounts are in INR lakh.
- Built by Anubhav Saxena with Claude as a build assistant. Logic and sample scenarios reflect how I run programs and operations.
