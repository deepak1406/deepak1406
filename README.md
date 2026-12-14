# Hi, I'm Deepak Yadav

**QA Lead | Test automation and AI quality** · New Delhi, India

I lead quality engineering at a KYC/document-verification SaaS company. I build test automation, release quality gates, and AI-assisted tools that help QA teams find problems earlier.

[LinkedIn](https://linkedin.com/in/deepak2910) · deepak.dy2910@gmail.com

---

## What I've built (at work, in summary)

The code for these projects belongs to my employer, so it isn't public. Below is what I built and what changed as a result.

### Selenium to Playwright migration
- Replaced a fragile Selenium suite with **Playwright (Python) + PyTest**.
- Test reliability went above **90%**, and the regression cycle dropped from **6 hours to 2**.
- The suites run nightly and before each release in **Jenkins and GitHub Actions**.

### QIS: an AI quality system for QA
An internal platform, built with **LangGraph**, that turns support and defect data into QA actions.
- **Ticket clustering:** groups support tickets into recurring defect patterns with **BERTopic, HDBSCAN and UMAP**. I checked the clusters by hand against real enterprise tickets.
- **AI-generated tests with a quality bar:** I generated a 30+ case API test suite with GPT and scored each case on relevance, correctness and completeness before adding it. After one regression slipped through, I added a check against existing regression coverage.
- **Prompt review:** I used **Langfuse** to review and correct prompts in the AI-assisted QA workflows.

### Agent-driven end-to-end testing
- Automated the product's document upload and download flows end to end using **Playwright MCP and Claude Code**.
- Built a QA Control Center to run and track these tests; it replaced our legacy testing tools.

### Performance and observability
- Profiled APIs with **JMeter** (load, stress, spike and soak tests) together with backend engineering, which helped improve response times by **25–35%**.
- Built **Grafana and Prometheus** dashboards for load-test visibility.

### QA process that sticks
- A Jira analysis found a **102-day** average wait in the "Ready for QA" queue. I presented it to product management, and we agreed on **four process changes**, including a two-gate release review and quality contracts signed off before coding starts.
- Shift-left testing and pre-release gates cut the production defect rate by about **30%**.

---

## Tools I use

- **Testing:** Playwright (Python), PyTest, Selenium, Postman, REST Assured, JMeter
- **AI and LLM quality:** LangGraph, Langfuse, MCP, Claude Code, BERTopic, HDBSCAN, UMAP
- **CI/CD and infrastructure:** GitHub Actions, Jenkins, Docker, Kubernetes, AWS
- **Observability:** Grafana, Prometheus
- **Languages:** Python, JavaScript, SQL

---

*Public demo projects are coming soon to this profile.*
