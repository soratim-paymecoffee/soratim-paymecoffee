# Part 1: Research Data Analyst Portfolios

**Lab:** 1.3.6 Lab - Research Portfolio Requirements
**Name:** Som Soratim (`soratim-paymecoffee`)

---

## Step 1: Portfolios reviewed

The starting point was the CareerFoundry article linked in the lab: [9 of the Best Data Analytics Portfolios on the Web](https://careerfoundry.com/en/blog/data-analytics/data-analytics-portfolio-examples/). Four portfolios from that list were studied closely.

| Portfolio | Link | Style | What stood out |
| --- | --- | --- | --- |
| Harrison Jansma | [harrisonjansma.com/archive](https://harrisonjansma.com/archive) | Personal website with strong personality | Homepage introduces him with a short quote, highlights three recent projects, and links out to each project instead of long case studies. His interests come through clearly. |
| Ger Inberg | [gerinberg.com](https://gerinberg.com/) | Simple WordPress site with filterable projects | After a short intro, projects come first. Visitors can filter by topic (data visualization, machine learning, web development). He embeds live interactive R Shiny apps so the work demonstrates the skill directly. |
| Anubhav Gupta | [binnie869.github.io](http://binnie869.github.io/) | Compact one-page portfolio | Very short: clear headline, brief intro, then two or three project case studies. Proves that a small number of polished projects beats a long list. |
| Maggie Wolff | [maggiewolff.github.io](https://maggiewolff.github.io/) | Accessible GitHub Pages site | Clean and simple to navigate. Organised into about me, CV, portfolio projects, talks, and blog, so a hiring manager can find exactly what they need quickly. |

Other styles noted from the article:

- **Storytelling with social impact:** Naledi Hollbruegge pairs an introduction with projects on discrimination and girls' rights.
- **Notebook-based:** James Le and Jessie-Raye Bauer present projects as Jupyter Notebooks or blog posts rather than a full website.
- **Interactive showcase:** Yan Holtz wraps each project in a self-contained case study with overview pop-ups.
- **Multimedia personal brand:** Tim Hopper uses articles, talks, and podcasts instead of project pages; suited to experienced professionals.

Range of content seen: project case studies, dashboards, notebooks, blog posts, CV, talks, testimonials, personal photos, and contact links.

Presentation styles seen: personal websites, GitHub Pages, one-page sites, GitHub README pages, embedded interactive dashboards, and blogs.

---

## Step 2: Projects that stood out

### From the portfolios reviewed

- **Perceptions of discrimination survey dashboard** (Naledi Hollbruegge) - Tableau dashboard turning survey results into an explorable story.
- **COVID-19 spread and global life expectancy visualizations** (Ger Inberg) - interactive R Shiny apps showing live data.
- **Travel time optimization with ant colony and genetic evolution** (James Le) - a notebook-based deep dive into an optimisation problem.
- **Fitbit API personal tracking** (Jessie-Raye Bauer) - the analyst turns her own device data into a project.
- **Interactive surfer travel and genotype sequencing case studies** (Yan Holtz) - varied datasets presented as self-contained stories.

Common pattern: each project starts from a question, uses a real dataset, and ends with a clear visual result.

### Projects I would like to pursue (local Cambodian data)

1. **Phnom Penh market price tracker.** Collect weekly wet-market prices for vegetables, meat, and staples. Compare prices across markets and districts, show trends in USD and Khmer Riel, and report what a standard basket costs over time.
2. **Motorbike delivery time analysis.** Using order timestamps from a delivery-style dataset, measure how long delivery takes by district, hour of day, and day of week, and find the on-time rate.
3. **Small shop sales analysis.** For a bakery or grocery stall, analyse daily sales, best sellers, slow movers, stockouts, and weekend versus weekday patterns - directly reusable for PhsarSrok once real order traffic exists.
4. **Student monthly spending survey.** Survey classmates on spending for food, transport, rent, and phone data; clean the responses and build a dashboard of average budget by category and accommodation type.
5. **Cambodian school enrolment trends.** Use public education statistics to show enrolment and completion trends by level and province, with clear charts and a short summary of gaps.

---

## Step 3: Chosen portfolio style

**Choice:** a GitHub-first portfolio with visual summaries, aimed at **frontend development and software QA** roles, while still keeping the Data Analysis Lifecycle layout required by this course.

- Each project lives in its own GitHub repository with a structured README using the **Data Analysis Lifecycle** outline (title, demo link, business understanding, data understanding, screenshots of results, technologies, setup, approach, status, credits).
- Each README opens with a hero screenshot and a compact table of key results, followed by screenshots of the interface and dashboards so an employer sees the outcome in seconds.
- The profile README acts as the landing page, featuring the best project first.
- For frontend and QA roles, I add a short "What I built and tested" section to project READMEs: screens tested, edge cases checked, and any bugs found and fixed.
- As skills grow, add a Tableau Public or Power BI dashboard link next to the README results as a supporting data skill.

**Why this style fits me and the role:**

- It shows real working proof: live demo link, screenshots, and clear setup steps that a reviewer can run.
- It is easy to scan: key points, short sections, and results up front.
- It uses my strengths as an IT student (Git, GitHub, frontend fundamentals) without needing to pay for or maintain a separate website.
- Frontend and QA employers look for working interfaces, attention to detail, and clear communication - screenshots, test notes, and step-by-step bug reports show exactly that.
- The data analysis sections stay in place because they are required by the lab and show that I can verify features with real data.

### Extra project ideas for frontend and QA practice

- **PhsarSrok QA test pack:** a test-case spreadsheet covering buyer, seller, and admin flows; screenshots for each pass/fail; bug reports with steps to reproduce; edge cases such as empty cart, invalid coupon, and out-of-stock items.
- **Accessibility and responsive audit:** check PhsarSrok and UniFind KH on mobile and desktop widths, keyboard navigation, contrast, and Khmer text rendering, then write a short findings report.
- **UniFind KH UI polish:** improve search filters and mobile layout, with before and after screenshots documented in the README.

---

## Step 4: Portfolio checklist

Update this checklist as course activities are completed.

### Foundations

- [x] Personal GitHub account with a clear username
- [x] Profile README on the GitHub profile page
- [ ] Profile README links to the live portfolio projects

### Project work

- [x] One featured project README using the Data Analysis Lifecycle outline
- [x] Live demo link in the project README
- [x] Screenshots of results / dashboards in the project README
- [ ] Two more projects with a clear business question each
- [ ] At least one project using a public dataset from Cambodia or the region
- [ ] One interactive dashboard published (Tableau Public, Power BI, or a web chart)

### Analysis skills evidence

- [x] SQL queries documented in a project README (PhsarSrok)
- [ ] Spreadsheet analysis (pivot tables, formulas) demonstrated in a file or screenshot
- [ ] One statistics-based analysis (trend, comparison, or correlation)
- [ ] Data cleaning steps written down for every project (source, issues found, fixes)

### Frontend skills evidence

- [ ] Two or more live deployed frontend projects linked on the profile README
- [ ] Responsive layout screenshots (mobile and desktop) in at least one project
- [ ] Component or state handling note (loading, empty, error states) in a project README
- [ ] Before and after screenshots for a UI improvement

### QA skills evidence

- [ ] Sample test-case table for one project (flow, steps, expected, actual, status)
- [ ] Two or more well-written bug reports (title, steps to reproduce, expected vs actual, evidence)
- [ ] Accessibility check notes (keyboard navigation, contrast, alt text)
- [ ] Automated tests run and documented (for example Vitest in PhsarSrok)

### Presentation

- [x] README written in plain language with key points and results up front
- [x] Technology badges and screenshot grid for quick scanning
- [ ] Short project summary post or presentation (slides, 5-10 minutes)
- [ ] Resume updated with links to the portfolio and projects

### Maintenance

- [ ] Checklist reviewed at the end of each course module
- [ ] Broken links checked before sharing with employers
