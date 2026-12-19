# Part 2: Data Analyst Skills Checklist

**Lab:** 1.3.6 Lab - Research Portfolio Requirements
**Name:** Som Soratim (`soratim-paymecoffee`)
**Region searched:** Phnom Penh, Cambodia (entry-level / junior data analyst roles)

---

## Step 1: Search for data analyst job skills

Job ads and skill guides were reviewed for the local market (Cambodian job boards such as BongThom, CamHR, Khmer24, and LinkedIn listings for Phnom Penh) together with the resources linked in the lab ([ZipRecruiter data analyst jobs](https://www.ziprecruiter.com/n/Data-Analyst-Jobs-Near-Me) and [Thinkful's entry-level data analyst guide](https://www.thinkful.com/blog/entry-level-data-analyst/)).

### Key observation

In Cambodia, junior data analyst ads commonly ask for **Excel/Google Sheets**, **SQL**, **Power BI or Tableau**, and clear communication in **English and Khmer**. Python is often listed as a plus at entry level and becomes a core requirement for analyst and data science roles.

### Entry-level versus experienced expectations

| Skill | Entry-level / junior expectation | Experienced expectation |
| --- | --- | --- |
| SQL | Write SELECT, WHERE, JOIN, GROUP BY, aggregate functions; understand basic schema | CTEs, window functions, query performance tuning, warehouse modelling |
| Microsoft Excel / Google Sheets | Formulas, sorting and filtering, pivot tables, basic charts | Power Query, macros, financial modelling, complex dashboards |
| Statistics | Mean, median, percentage, distribution, reading a trend correctly | Hypothesis testing, regression, experiment design, confidence intervals |
| Data visualization | Choose the right chart type; build a simple Power BI or Tableau dashboard | Dashboard design systems, DAX/calculated fields, storytelling with data, user testing |
| Python / R (bonus at entry) | Read and edit basic pandas or notebook code | Automation pipelines, statistical modelling, reproducible analysis |
| Data cleaning | Find missing values, duplicates, and inconsistent formats | Build repeatable cleaning and validation pipelines |
| Database basics | Understand tables, keys, relationships, basic security | Schema design, indexing, ETL/ELT, data quality rules |
| Presentation and communication | Explain findings clearly in writing or a short slide deck | Executive presentations, stakeholder management, influencing decisions |
| Critical thinking | Ask the right business question; notice when data looks wrong | Frame ambiguous problems, root-cause analysis, prioritisation |
| Git / version control | Commits, branches, pushing to GitHub | Pull requests, code review, CI workflows |

---

## Step 2: Data Analyst Skills Checklist

**Proficiency scale:** `none` | `basic` | `intermediate` | `advanced`

Proficiency is a self-assessment. This is a **conservative draft** based on evidence in the PhsarSrok project and coursework. Review every row in the "Your level" column and change any level that does not match how confident you feel.

### Technical skills

| Skill | Your level | Evidence from projects and study | Next step |
| --- | --- | --- | --- |
| SQL | intermediate | PhsarSrok README documents live SQL queries (GMV by stall, basket size, fulfillment mix, coupon cost, stockout risk, recurring revenue); Library System internship designed the database structure in MySQL; PhsarSrok schema uses constraints, triggers, and RPCs | Practise CTEs and window functions on the seeded database |
| Microsoft Excel / Google Sheets | basic | Coursework only; not yet used in a project | Build a pivot-table workbook from exported orders; add one chart |
| Statistics | basic | Uses averages and percentage splits (fulfillment mix, coupon cost ratio) in analysis queries | Run one trend or comparison analysis with a clear hypothesis |
| Data visualization | basic | PhsarSrok dashboards show metric cards and a fulfillment mix bar; screenshots embedded in README | Build a chart (Recharts or Power BI) for revenue by district and month |
| Power BI / Tableau | none | Not used yet | Take one short dashboard tutorial and publish a draft to Tableau Public |
| Python / pandas | none | Not used yet | Complete introductory notebook that loads the PhsarSrok schema or a CSV export |

### Data work

| Skill | Your level | Evidence from projects and study | Next step |
| --- | --- | --- | --- |
| Data cleaning | basic | Schema enforces integrity (`numeric(10,2)`, quantity > 0, stock >= 0, enums); seed data is re-runnable without duplicates | Document a cleaning exercise on a messy public CSV |
| Database and schema basics | intermediate | Designed the database structure for the Library System internship (Laravel, MySQL) and PhsarSrok tables, relationships, enums, and indexes; wrote RLS policies and triggers | Study query plans for the README queries |
| Git and GitHub | basic | Commits and pushes project changes; README, badges, and screenshot grid on GitHub; public library-app-local and practice-lab repos | Practise branches and pull requests on a practice repo |

### Bonus skills outside the core checklist

| Skill | Your level | Evidence |
| --- | --- | --- |
| Web development | basic | HTML, CSS, PHP, Laravel; ReabTouk and UniFind KH deployed on Vercel |
| Mobile development | basic | Flutter and Dart; LibraryApp with Supabase Auth and PostgreSQL RLS |

### Professional skills

| Skill | Your level | Evidence from projects and study | Next step |
| --- | --- | --- | --- |
| Presentation and communication | basic | Project README written in plain language with a short scenario, key points, and results table | Prepare a 5-minute walkthrough of PhsarSrok results |
| Critical thinking | basic | Defined six business questions before designing the schema; linked each metric to a formula | Add a short "what decision this changes" note to each project analysis |
| Problem framing | basic | Translated local marketplace problems (dual currency, single-stall checkout, stock tracking) into data requirements | Write a one-page problem statement for a second project |

---

## Checklist update log

Update this table as each item is learned and practised.

| Date | Skill updated | Old level | New level | Evidence |
| --- | --- | --- | --- | --- |
| 2026-12-19 | Initial draft created | - | - | Baseline from PhsarSrok project |

---

## Reminder from the lab

- Continuously update your resume and portfolio as you progress through this checklist.
- Re-rate each skill at the end of every course module and add new evidence links.
- Keep the portfolio README in sync with any improvement in a skill.
