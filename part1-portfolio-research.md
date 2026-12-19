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

**Choice:** a GitHub-first portfolio with visual summaries.

- Each project lives in its own GitHub repository with a structured README using the **Data Analysis Lifecycle** outline (title, demo link, business understanding, data understanding, screenshots of results, technologies, setup, approach, status, credits).
- Each README opens with a hero screenshot and a compact table of key results, followed by screenshots of the dashboards so an employer sees the outcome in seconds.
- The profile README acts as the landing page, featuring the best project first.
- As skills grow, add a Tableau Public or Power BI dashboard link next to the README results.

**Why this style fits me and the role:**

- It shows real working proof: live demo link, screenshots, and runnable SQL queries.
- It is easy to scan: key points, short sections, and results up front.
- It uses my strengths as an IT student (Git, GitHub, web fundamentals) without needing to pay for or maintain a separate website.
- It matches what entry-level employers check first: can this person organise data, ask a business question, and communicate the answer clearly?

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

- [ ] SQL queries documented in a project README
- [ ] Spreadsheet analysis (pivot tables, formulas) demonstrated in a file or screenshot
- [ ] One statistics-based analysis (trend, comparison, or correlation)
- [ ] Data cleaning steps written down for every project (source, issues found, fixes)

### Presentation

- [x] README written in plain language with key points and results up front
- [x] Technology badges and screenshot grid for quick scanning
- [ ] Short project summary post or presentation (slides, 5-10 minutes)
- [ ] Resume updated with links to the portfolio and projects

### Maintenance

- [ ] Checklist reviewed at the end of each course module
- [ ] Broken links checked before sharing with employers
