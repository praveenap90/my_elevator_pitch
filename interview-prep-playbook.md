# Interview Prep Playbook

Elevator pitch, projects and behavioral answers. Exported from the Interview Prep Playbook page on 2026-10-19.

- [Elevator Pitch](#elevator-pitch)
- [Personal Projects](#personal-projects)
- [Work Projects](#work-projects)
- [Behavioral Questions](#behavioral-questions)

## Elevator Pitch

### Introduction

I'm Praveena Pusuluri, a Principal Associate in Payments Analytics at Capital One, with six-plus years building automated reporting and data pipelines in financial services.

### How you started

I started my journey in audit analytics and later in CRM analytics. That gave me a strong foundation in analyzing and improving risk-related processes. Along the way I picked up Snowflake, Python, Airflow, Tableau, and GitHub, and I got comfortable adapting quickly to new tools and data environments.

### Your current role

Today I own the Snowflake ETL behind BIN inventory reporting: 7.76 million records from 11 sources, delivered through governed executive dashboards.

### What you enjoy most

What I enjoy most is replacing manual, error-prone work with self-service systems. I worked on automated risk and compliance pipelines with Airflow, cutting manual effort by up to 50%, and built Tableau dashboards for risk and control monitoring.

### Why this role

I work closely with business and oversight stakeholders and I take projects from identifying the problem through implementation. I'm excited to bring that experience to this role and support the team's risk monitoring goals.

### Full read-aloud script

I'm Praveena Pusuluri, a Principal Associate in Payments Analytics at Capital One, with six-plus years building automated reporting and data pipelines in financial services.

I started my journey in audit analytics and later in CRM analytics. That gave me a strong foundation in analyzing and improving risk-related processes. Along the way I picked up Snowflake, Python, Airflow, Tableau, and GitHub, and I got comfortable adapting quickly to new tools and data environments.

Today I own the Snowflake ETL behind BIN inventory reporting: 7.76 million records from 11 sources, delivered through governed executive dashboards.

What I enjoy most is replacing manual, error-prone work with self-service systems. I worked on automated risk and compliance pipelines with Airflow, cutting manual effort by up to 50%, and built Tableau dashboards for risk and control monitoring.

I work closely with business and oversight stakeholders and I take projects from identifying the problem through implementation. I'm excited to bring that experience to this role and support the team's risk monitoring goals.

## Personal Projects

_No personal projects added yet._

## Work Projects

### BIN Inventory Management

**30-second version**

I own the Snowflake pipeline behind our BIN inventory reporting. It consolidates 7.76 million records from 11 sources into one master dataset. Work that took weeks of comparing Excel sheets by hand now comes from a quick snapshot, and leadership gets one governed view in Tableau. The hardest part was reconciling sources that tracked BINs at 6 and 8 digits, so I standardized the naming, split the ranges, and tied everything back to each source.

**Cue words**

7.76M records, 11 sources, weeks to a snapshot, one governed view, 6 vs 8 digit reconciliation, data dictionary

**Role and employer**

Principal Associate, Payments Analytics, Capital One (Jan 2026 to present)

**Situation**

Our BIN (Bank Identification Number) inventory reporting was largely manual. Data lived across 11 different sources, and reporting on capacity, status, network, and product code meant stitching together extracts by hand. It was slow, error-prone, and hard to trust at scale, with more than 7.76 million records involved.

**Task**

I owned the design and delivery of an end-to-end Snowflake ETL architecture that would replace the manual process with automated, reliable BIN inventory reporting across those four dimensions.

**Action**

I handled the pipeline from source to report:

- Designed the ingestion and staging layers in Snowflake, landing raw data first and then transforming it into clean, reporting-ready tables.
- Built transformation logic to standardize and validate BIN records, including deduplication and handling of status changes.
- Modeled the data so capacity, status, network, and product-code views could all be produced from the same trusted dataset.
- Automated scheduling so reports refresh without manual intervention.
- Added data quality checks and reconciliation so numbers could be verified against source.

**Result**

The pipeline now consolidates 7.76M+ records from 11 data sources into master BIN data and delivers automated BIN inventory reporting. Work that used to take weeks of manually comparing individual Excel sheets now comes from a quick snapshot. It also improved consistency and accuracy, and gave stakeholders a single source of truth for inventory decisions.

**Tools and systems**

Snowflake (ingestion, staging, transformation and scheduling) with Tableau executive dashboards.

**Challenges and how you solved them**

Hardest part: reconciling BINs across sources. Each source named attributes differently, and much of the data had been maintained manually, so the documents had errors. Some ranges were tracked at 6 digits and others at 8, so one 6-digit range could map to several 8-digit ranges, and the sources did not agree on which level they were describing.

I needed one trusted, reconciled view that could be traced back to every source. I profiled each source first to find where names, formats, and values diverged, instead of assuming they matched. I normalized attribute names to a single convention based on the existing documentation, so the mapping was defensible and not arbitrary, and I normalized values (status, network, product code) so the same thing was represented the same way everywhere. For the 6 versus 8 digit problem, I split the affected ranges into a consistent granularity, applied the business logic at that level, and reconciled back to each original source so nothing was lost or double counted. I investigated every mismatch instead of silently dropping or overwriting records.

Result: the sources now reconcile to one consistent dataset, the risk of manual error is much lower, and the reporting logic runs on clean, standardized data.

**What you did beyond the task**

The knowledge about how these sources differed lived in people's heads or in scattered, error-prone documents, so anyone new to the data would hit the same mismatches. Beyond delivering the pipeline, I built a master data dictionary defining each attribute, its standardized name, valid values, and how it maps to each source. I also documented the process, the mismatches I found, and the current state of the data.

Result: people working on this data have a single reference, onboarding is faster, the same mismatches do not have to be rediscovered, and the reporting is easier to audit and maintain.

**Spoken versions**

Hardest part: The hardest part was reconciliation. Every source named things differently, and because of manual maintenance there were errors in the documents. The biggest challenge was that some ranges were at 6 digits and others at 8, so I had to split those ranges, apply the logic at a consistent level, and then tie everything back to each source. I standardized the naming and values based on the existing documentation first, then built the logic on top of that.

What I did beyond the task: Rather than just fixing the data, I wanted to make sure the problem stayed fixed. I built a master data dictionary and documented the mismatches, the process, and the current state, so anyone working on this later has a clear source of truth.

### Control Effectiveness Dashboard (Oversight Monitoring)

**30-second version**

In Oversight Monitoring, control effectiveness was tracked in spreadsheets, so it was hard to tell high-level risk signals from detailed control changes. I redesigned the reporting instead of just digitizing it: a summary KRI/KPI view for leadership, drill-downs for control-level changes, trend views for recurring issues, and filters and search, all on an automated Snowflake and Airflow pipeline with validation checks. It became the team's standard reporting tool.

**Cue words**

Spreadsheets, summary first and detail on demand, drill-downs, trends, filters and search, Airflow and validation, team standard

**Role and employer**

Lead Data Science Analyst, Discover (Sep 2024 to Dec 2025)

**Situation**

In the Oversight Monitoring team, control effectiveness tracking was managed through spreadsheets, which made it difficult to distinguish between high-level risk indicators and detailed control-level changes. This often caused confusion during governance reviews and required additional manual explanations.

**Task**

I was responsible for supporting reporting, but I saw that the way information was structured needed to change, so stakeholders could quickly interpret both the summary risk signals and the underlying control details.

**Action**

Instead of just digitizing the existing process, I redesigned the reporting structure:

- Separated KRI/KPI summary metrics into a high-level dashboard view for leadership.
- Created drill-down views with detailed control changes, including design updates and effectiveness trends.
- Added time-based trend visualizations to highlight recurring issues, not just point-in-time status.
- Added dynamic filters and keyword search so users can quickly find specific controls.
- Automated the data pipeline from Snowflake with Airflow and added validation checks to keep the reporting accurate.

This matched how risk and audit stakeholders actually consume information: summary first, detail on demand.

**Result**

The dashboard significantly improved clarity in governance meetings, reduced the need for manual explanations, and enabled faster identification of recurring control issues. It also improved audit readiness by clearly separating high-level risk indicators from supporting detail, and it became the standard reporting tool for the team.

**Tools and systems**

Snowflake and Airflow for the pipeline, Tableau for the dashboard.

### Payments Waivers Dashboard (Salesforce Data)

**30-second version**

I built a Tableau dashboard on Salesforce data that gave one unified view of waiver status across the DN and DCI categories: approved, expired, declined, and expiring, with filters and historical trends. It enabled proactive follow-up on expiring waivers and supported client-level reporting. I also flagged Salesforce connection limits and adjusted the design around them.

**Cue words**

No unified view, Tableau on Salesforce, approved/expired/declined/expiring, filters, historical trends, Salesforce connection limits

**Situation**

There was no unified view to monitor the status of different waiver types across the DN and DCI categories.

**Task**

Create a dashboard to track approved, expired, declined, and expiring waivers, with segmentation and historical trends, using Salesforce data.

**Action**

Using Salesforce data, I built a Tableau dashboard with filters for client type, expiration buckets, and waiver type, plus historical trend analysis. I also flagged Salesforce connection limits and adjusted the design accordingly.

**Result**

Improved visibility into the waiver lifecycle, enabled proactive follow-up on expiring waivers, and supported client-level reporting needs.

**Tools and systems**

Salesforce data and Tableau.

**Challenges and how you solved them**

Salesforce connection limits. I flagged them and adjusted the design accordingly.

### Consent-order remediation analytics

**30-second version**

At Discover, I worked on a consent-order remediation where student loan customers who should have had interest waived after natural disasters were charged interest between DRPs. I translated the business logic into code to identify the impacted customers, and passed the list to business partners so customer harm was avoided.

**Cue words**

Consent order, interest waiver, impacted customers, business logic to code, avoided customer harm

**Role and employer**

Senior Data Science Analyst, Discover Products Inc. (Sep 2022 to Sep 2024)

**Situation**

A regulatory consent-order remediation effort at Discover. Interest waivers are issued to student loan holders during natural disasters, but due to systemic issues, some customers were charged interest between DRPs.

**Task**

Identify the impacted customers who might be eligible for an interest reduction, accurately and on time.

**Action**

I developed an understanding of the business logic and translated it into code to accurately identify the impacted population.

**Result**

I identified the impacted customers and passed those inputs to business partners so customer harm was avoided, which supported timely and accurate remediation.

### Watchlist Management Automation (OFAC)

**30-second version**

I automated the daily OFAC, CAPTA, and 311 watchlist checks that compliance teams were doing by hand. A Python job pulls the daily updates, compares them with internal data, and generates Excel reports on monthly sheets, so checks are consistent and watchlist matching is more reliable.

**Cue words**

Manual daily checks, Python scrape, compare to internal data, monthly Excel reports, year-change fix

**Situation**

Compliance teams manually checked the OFAC, CAPTA, and 311 watchlists every day and compared them with internal data, which was time-consuming and error-prone.

**Task**

Automate the end-to-end process of fetching and comparing the daily sanctions data.

**Action**

I used Python to scrape the daily updates from the OFAC website and compare them with internal data from ESLS Operations Strategy. I then auto-generated Excel reports organized into monthly sheets.

**Result**

Saved significant manual effort, made the daily compliance checks consistent, and improved the reliability of watchlist matching and tracking.

**Tools and systems**

Python and Excel.

**Challenges and how you solved them**

The reports were organized into monthly sheets, and the data updated smoothly from month to month. The logic failed when the year changed, so I worked out why it broke and fixed it.

## Behavioral Questions

### Tell me about a time you improved a process.

_Theme: Impact_

**Short answer**

At Capital One, BIN inventory reporting was largely manual: data lived in 11 sources and people stitched extracts together by hand, which took weeks and was hard to trust. I designed and owned a Snowflake ETL pipeline that consolidates 7.76 million records into one master dataset, with automated refresh and data quality checks. Work that took weeks of comparing Excel sheets now comes from a quick snapshot, and leadership has one governed view. I also built a master data dictionary so the fixes stay fixed.

**Cue words**

Manual BIN reporting, 11 sources, Snowflake ETL, 7.76M records, weeks to a snapshot, data dictionary

**Situation**

Our BIN inventory reporting at Capital One was largely manual. Data lived across 11 different sources, and reporting on capacity, status, network, and product code meant stitching extracts together by hand. It was slow, error-prone, and hard to trust at scale.

**Task**

I owned the design and delivery of an end-to-end Snowflake ETL architecture to replace the manual process with automated, reliable reporting.

**Action**

I designed the ingestion and staging layers in Snowflake, built logic to standardize, validate, and deduplicate the BIN records, and modeled the data so every view comes from the same trusted dataset. I automated the refresh and added data quality checks and reconciliation against source. I also reconciled sources that tracked BINs at 6 and 8 digits, and built a master data dictionary and documentation so the same mismatches do not have to be rediscovered.

**Result**

The pipeline consolidates 7.76M+ records from 11 sources into master BIN data. Work that used to take weeks of manually comparing Excel sheets now comes from a quick snapshot, and stakeholders have a single source of truth for inventory decisions.

### Tell me about a time you had to explain complex data findings to a non-technical audience. How did you ensure they understood?

_Theme: Impact_

**Short answer**

In an internal audit of a bank's trading operations, I presented trade settlement delays to senior management who were not technical. I cut the analysis down to a few key visuals, focused on business impact, and used analogies and real examples. They grasped the issue quickly and approved an action plan that improved the settlement process.

**Cue words**

Trading ops audit, settlement delays, few key visuals, business impact, analogies, action plan

**Situation**

During an internal audit of a bank's trading operations, I was asked to present my findings on trade settlement delays to senior management, most of whom did not have a technical background.

**Task**

I needed to turn a complex data analysis into something they could understand and act on.

**Action**

I reduced the analysis to a few key visualizations and focused on the business impact instead of the technical detail. I used analogies and real-world examples to show how the delays could affect the bank's operations and compliance.

**Result**

The presentation was well received, and senior management quickly grasped the significance of the issue. That led to a prompt action plan to address the delays and, ultimately, a better settlement process.

### What is your short-term and long-term goal?

_Theme: Goals_

**Short answer**

Short term, I want to learn the team and the data, find where the manual effort and bottlenecks are, and automate them so teams get accurate information faster. Long term, I want to grow into a strategic role leading data initiatives, influencing risk and compliance decisions, and mentoring others.

**Cue words**

Learn the business, find bottlenecks, automate, lead data initiatives, mentor

**Short-term**

In the short term, I want to understand how the team works, build a strong foundation in the business and its data, see where the manual effort and bottlenecks are, and find ways to automate and streamline them. I want to add value by building scalable data solutions and improving reporting efficiency, so that teams get accurate information faster and with less manual effort.

**Long-term**

In the long term, I aim to grow into a strategic role where I can lead data initiatives, influence risk and compliance decisions, and mentor others, bridging the gap between data, business, and governance.

### Why should we hire you?

_Theme: Fit_

**Short answer**

I bring a strong mix of technical skills, business understanding, and proven results in building solutions that directly support risk, compliance, and operational goals. In the first half of 2025 I delivered Tableau dashboards and automated workflows for control monitoring, issue validation, payment oversight, and watchlist compliance, replacing manual processes with scalable, real-time tools. I work well across teams, I'm strong in Python, SQL, Tableau, and Snowflake, and I stay focused on outcomes.

**Cue words**

Skills, business, results; 2025 dashboards; cross-functional; Python, SQL, Tableau, Snowflake; outcomes

**Proven results**

You should hire me because I bring a strong combination of technical skills, business understanding, and proven results in building solutions that directly support risk, compliance, and operational goals. In the first half of 2025, I delivered several Tableau dashboards and automated workflows that enhanced control monitoring, issue validation, payment oversight, and watchlist compliance, many of which replaced manual processes with scalable, real-time tools.

**Teamwork and leadership**

I've worked with cross-functional teams, handled shifting priorities, and led projects from problem identification through implementation.

**Technical skills**

I'm highly proficient in Python, SQL, Tableau, and Snowflake, and I recently completed an advanced Python certification to deepen my automation capabilities.

**Mindset and close**

Most importantly, I'm proactive, adaptable, and focused on delivering outcomes that add real value. I'm confident I can contribute quickly, while continuing to learn and grow with the team.

### Why are you looking to move?

_Theme: Fit_

**Short answer**

I've had a great experience applying data analytics in risk management and internal audit, and now I want a new challenge: a larger, more complex portfolio where I can help shape strategy. This role's focus on using analytics to optimize processes is something I'm passionate about, and it fits my long-term goals.

**Cue words**

Positive about current role, new challenge, larger portfolio, shape strategy, optimize processes

**Your answer**

I've had a great experience in my current role, in applying data analytics in internal audit, risk management. However, I'm looking for a new challenge that can help me continue to grow and develop my skills. However, I'm seeking a position that allows me to apply these skills in a larger, more complex portfolio and contribute to shaping strategies. This opportunity excites me because of its focus on leveraging analytics to optimize collections processes, which is something I'm passionate about and eager to explore further. I'm excited about the chance to contribute to a dynamic team and take on new challenges that align with my long-term career goals.

### Why do you want to work for us?

_Theme: Fit_

**Short answer**

My background in risk analytics, issue validation, and internal audit gives me a strong foundation in control testing and data-driven analysis. This role combines my SQL and Tableau skills with my passion for insights that drive better decisions, and I'm drawn to the complexity of the work and how your team uses data to shape strategy.

**Cue words**

Background, SQL and Tableau, complexity, how they use data, detect risks early

**Generic answer**

With my background in risk analytics, issue validation, and internal audit, I'm excited to bring a strong foundation in control testing and data-driven analysis to your team. This role is a great fit because it combines my SQL and Tableau skills with my passion for uncovering insights and driving better decisions. I'm particularly drawn to the complexity and impact of the work, and to how your organization uses data to shape smart strategy. I'm eager to contribute in a collaborative environment where I can help detect emerging risks early and deliver clear, actionable insights to leadership.

### A stakeholder says your dashboard numbers don't match theirs. What do you do?

_Theme: Conflict_

**Short answer**

I stay curious, not defensive. I ask which report and filters they used, reconcile totals, date ranges, and definitions, then trace lineage back to the source. It's usually a definition or filter difference. I document it and agree on the source of truth. If it's my error, I own it, fix it, and add a check so it can't recur.

**Cue words**

Curious not defensive, ask filters, reconcile, trace lineage, document, own it

**Your answer**

I stay curious, not defensive. I ask what report and filters they used, then reconcile the two at a high level (totals, date ranges, definitions), then trace lineage back to source. Usually it's a definition or filter difference. I document the finding and agree on the source of truth. If it's my error, I own it, fix it, and add a check so it can't recur.

### How would you use AI in Finance analytics?

_Theme: Technical_

**Short answer**

I'd use AI to cut manual work and surface insights sooner: automating reconciliations and first-draft commentary, detecting anomalies earlier, and improving forecasts. With governance: validate outputs against source data, keep a human reviewer, and protect sensitive data.

**Cue words**

Automate, detect, forecast, govern

**Your answer (draft)**

I'd use AI to remove manual work and surface insights sooner, while keeping people accountable for the decisions. First, automation: AI can speed up repetitive work like reconciling data sources, drafting SQL, and writing first-pass commentary on variances, so analysts spend their time on judgment. Second, detection: I've already used anomaly detection to surface risk indicators, and I'd extend that with models that flag unusual transactions or trends earlier. Third, forecasting: models that improve forecasts for things like volumes, expenses, and portfolio performance. Throughout, I'd build in governance: validate model outputs against source data, document assumptions, keep a human reviewer in the loop, and protect sensitive data. The goal is faster, more accurate reporting that leadership can trust.

### How do you approach newly assigned tasks or projects? What do you do when a task or project is assigned to you?

_Theme: Ambiguity_

**Short answer**

I clarify the main goal, break it into smaller milestones, identify who is involved, and plan my tasks. Then I set regular check-ins to track progress and catch problems early. On BIN inventory reporting, for example, I split the work into the Snowflake ETL, the multi-dimension reporting, and the automated dashboards.

**Cue words**

Goal, milestones, people, plan, check-ins

**Your answer**

When a new project is assigned to me, I start by making sure I understand the main goal and what success looks like, then I break it into smaller milestones that lead to it. Next, I identify the teammates and stakeholders involved and plan my tasks around those milestones and the timeline. Finally, I set up regular check-ins to track progress and catch unexpected problems early, so we can adjust before they put the deadline at risk.

**Example (draft)**

A good example is the BIN inventory reporting I own at Capital One. The main goal was one governed view of the full BIN landscape. I broke it into smaller goals: a Snowflake ETL that processes more than 7.7 million records, reporting across capacity, status, network, and product-code dimensions, and automated executive dashboards in Tableau. I also built a master data dictionary and process documentation, so the definitions are clear and others can follow the pipeline. The result is a centralized Snowflake and Tableau reporting ecosystem that gives leadership real-time monitoring of the BIN inventory.

### Have you ever given negative feedback to anyone on the team?

_Theme: Teamwork_

**Short answer**

I haven't had to give formal negative feedback yet, but I would do it privately and promptly, focused on specific behavior and its impact, with a suggested way forward. I also welcome feedback from anyone, because teams cannot progress without it.

**Cue words**

Honest, private, specific, way forward, welcome feedback

**Your answer**

I haven't had to give formal negative feedback to a teammate yet, but I understand why it matters. An organization cannot succeed unless feedback flows freely in all directions, regardless of rank. I wouldn't hesitate to give it. I would do it privately and promptly, focus on specific behavior and its impact instead of the person, and suggest a way forward. I'm also ready to receive feedback from anyone, because we cannot progress without giving and receiving it.

### Sometimes it is just not possible to get everything on your to-do list done. Tell me about a time your responsibilities got overwhelming. What did you do?

_Theme: Deadlines_

**Short answer**

I was building the waiver lifecycle dashboard from Salesforce data while also supporting ongoing stakeholder reporting requests, and the timelines overlapped. I ranked my tasks by urgency and business impact, aligned with stakeholders on priorities, and delivered the high-impact items first, like an accurate weekly refresh and the key metrics, scheduling the rest for later. I also reused Tableau components and automated parts of the data preparation. I delivered the dashboard on time and kept stakeholders informed throughout.

**Cue words**

Waiver lifecycle dashboard, ranked by impact, aligned with stakeholders, high-impact first, reused and automated, on time

**Situation**

I was working on the waiver lifecycle dashboard using Salesforce data while also supporting ongoing reporting requests from stakeholders. The workload became overwhelming because of tight timelines and overlapping priorities.

**Task**

Deliver the dashboard on time and keep up with stakeholder requests without losing accuracy.

**Action**

I broke my tasks down by urgency and business impact, then aligned with stakeholders to clarify priorities and set realistic expectations. I focused on high-impact items first, such as an accurate weekly refresh and the key metrics, and scheduled less critical enhancements for later. I also streamlined my workflow by reusing existing Tableau components and automating parts of the data preparation.

**Result**

I delivered the dashboard on time, kept the data accurate, and kept stakeholders informed throughout the process.

### Tell me about a time you had to deliver a difficult message that you suspected would not be well received. How did you deliver the message, and what was the result?

_Theme: Conflict_

**Short answer**

While building a DN/DCI waivers dashboard for the risk team, I found significant data inconsistencies and Salesforce to Snowflake connection limitations at the source. Fixing them meant delaying a release stakeholders were expecting. I called a meeting, showed the problem with data examples, explained the impact on audit and reporting accuracy, and came with a revised timeline and a plan to fix and validate the data. They did not love the delay at first, but they appreciated the transparency, and we delivered a more reliable solution.

**Cue words**

DN/DCI waivers dashboard, data inconsistencies, delay, meeting with examples, revised timeline and fix plan, more confidence

**Situation**

While working on a DN/DCI waivers dashboard for the risk team, I identified significant data inconsistencies and Salesforce to Snowflake data connection limitations coming from the sources. Fixing the issue meant delaying the dashboard release, which stakeholders were already expecting.

**Task**

Communicate the delay while maintaining trust, and make sure the team understood the risk of proceeding with inaccurate data.

**Action**

I approached it proactively. I scheduled a meeting with stakeholders, explained the issue clearly using data examples, and outlined the potential impact on audit and reporting accuracy. Instead of just presenting the problem, I proposed a revised timeline along with a plan to fix and validate the data.

**Result**

The delay was not well received at first, but the stakeholders appreciated the transparency and agreed with the approach. We delivered a more reliable solution, and it strengthened confidence in our reporting process.

### How do you manage tight deadlines?

_Theme: Deadlines_

**Short answer**

I focus on prioritization, clarity, and efficiency. I split work into critical and non-critical tasks, align with stakeholders on what must ship versus what can be phased, and plan short milestones. I flag risks and dependencies early so there are no surprises. On a risk dashboard with weekly refreshes, I prioritized pipeline stability first and automated repetitive steps, so I met deadlines without compromising quality.

**Cue words**

Critical vs non-critical, align with stakeholders, short milestones, flag risks early, pipeline stability first, automate

**Your answer**

I manage tight deadlines by focusing on prioritization, clarity, and efficiency. First, I break the work into critical and non-critical tasks and align with stakeholders on what must be delivered versus what can be phased. Then I create a structured plan with short milestones and track progress closely.

I also communicate proactively if there are risks or dependencies, so there are no surprises. For example, while working on a risk dashboard with weekly refresh requirements, I prioritized data pipeline stability first and automated repetitive steps, which helped me meet deadlines consistently without compromising quality.

Overall, I stay organized, communicate early, and focus on delivering the highest-impact work first.

### Tell me about a time you disagreed with your manager.

_Theme: Conflict_

**Short answer**

My manager wanted to skip a data validation step to hit a tight deadline. I respectfully explained the risk of inaccurate reporting and suggested a compromise: deliver the critical KPIs immediately while completing full validation in parallel. My manager agreed, and we delivered on time without compromising data quality. I raise concerns with a solution, not just a disagreement.

**Cue words**

Skip validation, explained the risk, compromise, critical KPIs first, validate in parallel, on time

**Situation**

My manager wanted to skip a data validation step to meet a tight deadline.

**Task**

Protect the accuracy of the reporting without missing the deadline.

**Action**

I respectfully explained the potential risks of inaccurate reporting and suggested a compromise: prioritize the critical KPIs for immediate delivery while completing full validation in parallel.

**Result**

My manager agreed, and we delivered on time without compromising data quality. I focus on respectfully raising concerns with solutions rather than just disagreeing.

### How have you supported teammates beyond your role level?

_Theme: Leadership_

**Short answer**

Across several projects I supported teammates, including senior ones, with Tableau dashboard builds and Snowflake table research: finding the right backend tables, optimizing queries, and designing layouts that match team standards. I also wrote GitHub job aids for Streamlit setup and Vault credential creation, and led a Streamlit knowledge session for the team. I see knowledge sharing as risk reduction: the more people understand a system, the stronger support becomes.

**Cue words**

Tableau builds, Snowflake table research, query optimization, GitHub job aids, Streamlit session, knowledge sharing reduces risk

**Your answer**

Across multiple projects, I supported teammates, including senior members, with Tableau dashboard builds and Snowflake table research. I often helped identify the right backend tables, optimize queries, and design layouts aligned with team standards. I also created GitHub job aids for Streamlit setup and Vault credential creation, and led a Streamlit knowledge session for the team. I see knowledge sharing as operational risk reduction: when more people understand the system, support becomes stronger.

### How do you ensure data accuracy in dashboards?

_Theme: Technical_

**Short answer**

I validate source samples, confirm metric definitions with stakeholders, test calculation logic, and perform trend sanity checks. In control testing projects, I also validated SQL and logic directly before publishing results.

**Cue words**

Source samples, metric definitions with stakeholders, calculation logic, trend sanity checks, SQL validation

**Your answer**

I validate at three levels: source check, logic check, and trend sanity check.

I sample source records from Snowflake or ServiceNow, validate aggregation logic, and compare trends against expected operational behavior. In control testing projects, I also validated code logic directly. For high-risk metrics like approval rates and waivers, I review definitions with stakeholders before finalizing calculations.

### Questions still to answer

- Tell me about a time you disagreed with a teammate. (Teamwork)
- Describe a project where you depended on other teams to finish. (Teamwork)
- Tell me about a time you led without formal authority. (Leadership)
- Describe a time you mentored or trained someone. (Leadership)
- Tell me about a time stakeholders gave you conflicting priorities. (Conflict)
- Describe a time you pushed back on a request. (Conflict)
- Tell me about a mistake you made and what you did about it. (Failure)
- Describe a project that did not go as planned. (Failure)
- Tell me about a time you worked with unclear requirements. (Ambiguity)
- Describe a time you had to learn a new tool or domain quickly. (Ambiguity)
- Tell me about a time you delivered under a tight deadline. (Deadlines)
- Describe how you prioritize when everything is urgent. (Deadlines)
- Tell me about a time you used data to change a decision. (Impact)
