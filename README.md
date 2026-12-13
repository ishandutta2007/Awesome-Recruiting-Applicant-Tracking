# Awesome-Recruiting-Applicant-Tracking

# Top Recruiting & Applicant Tracking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Applicant Tracking, Hiring Pipelines & Self-Hosted Recruitment Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Recruiting & Applicant Tracking**. These tools help hiring teams publish jobs, capture applications, move candidates through structured pipelines, and collaborate on interviews—replacing spreadsheets and email threads with auditable, searchable workflows.

**Examples** include Greenhouse, Lever, Ashby, Workable, JazzHR, SmartRecruiters, iCIMS, Breezy HR, Teamtailor, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence** spanning established legacy systems and a newer generation of AI-assisted platforms. **OpenCATS** is the longest-running self-hosted ATS, battle-tested but dated and community-supported only . **Niyam** and **OpenRecruit** represent modern alternatives with structured interviews, audit trails, and verification-first AI screening . **Odoo Recruitment** and **Frappe HR** embed applicant tracking within broader ERP/HRMS suites . The gap versus SaaS is polish and automation depth—no open-source project matches Greenhouse's structured hiring methodology or Ashby's analytics breadth, and self-hosting shifts security and maintenance to you .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Greenhouse](https://www.greenhouse.io/)**  
  Structured hiring platform emphasizing consistent interview kits, scorecards, and debrief workflows; widely adopted for reducing bias and improving hiring decisions.

- **[Lever](https://www.lever.co/)**  
  Talent acquisition suite combining ATS and CRM capabilities; strong for building talent pipelines and nurturing passive candidates alongside active applications.

- **[Ashby](https://www.ashbyhq.com/)**  
  All-in-one recruiting platform with ATS, scheduling, analytics, and sourcing; positioned as a modern alternative to Greenhouse and Lever with deeper native reporting.

- **[Workable](https://www.workable.com/)**  
  Recruiting software with job posting distribution, candidate sourcing, and collaborative hiring workflows; popular with small and mid-sized businesses.

- **[JazzHR](https://www.jazzhr.com/)**  
  Affordable ATS for small businesses; covers job posting, candidate tracking, and interview scheduling without enterprise complexity.

- **[SmartRecruiters](https://www.smartrecruiters.com/)**  
  Enterprise-grade talent acquisition suite with a marketplace of integrated assessment and sourcing tools; suited for high-volume and global hiring.

- **[iCIMS](https://www.icims.com/)**  
  Enterprise talent cloud with ATS, CRM, and onboarding; deep customization and integrations for large organizations.

- **[Breezy HR](https://breezy.hr/)**  
  Visual recruiting pipeline with drag-and-drop Kanban stages, video interviewing, and career site builder; suited for growing teams.

- **[Teamtailor](https://www.teamtailor.com/)**  
  Recruiting platform with a strong employer branding focus, career site builder, and candidate experience features; widely used in Europe.

## Open-Source GitHub Projects

- **[OpenCATS](https://github.com/opencats/OpenCATS)**  
  The most established open-source ATS (free, community-maintained, PHP/MariaDB). Covers candidate management, resume parsing, job orders, pipelines, and recruiting CRM for staffing agencies and internal teams . **Caveats**: Lighter on features than paid ATS platforms; no help desk—community support only; security, backups, and uptime are your responsibility . Requires PHP 8.4+ and MariaDB .

- **[Niyam ATS](https://github.com/imrohit4077/niyam)**  
  Modern full-stack ATS positioned as an alternative to Greenhouse, Lever, and SmartRecruiters. Features multi-workspace tenancy, configurable per-job pipelines, interview kits and scorecards, referral tracking, stage-triggered e-signatures, and audit logging . Built with FastAPI and React/TypeScript; requires PostgreSQL and optional S3-compatible storage (MinIO) for resumes .

- **[OpenRecruit](https://github.com/clawnify/OpenRecruit)**  
  Open-source ATS with a **verification-first AI screening approach**: every claim the AI makes about a candidate must carry a quote from the CV, mechanically checked against the uploaded document before counting. Unverified claims are excluded from scores. Includes Kanban pipeline, talent pools, branded careers site (`/careers`), job feeds, and JSON API . Positioned as an alternative to Workable, Greenhouse, Teamtailor, and Lever .

- **[Odoo Recruitment](https://github.com/odoo/odoo/tree/master/addons/hr_recruitment)**  
  Recruitment module within Odoo's open-source ERP (LGPL). Covers job positions, job board posting, candidate applications, Kanban pipeline with custom stages, resume indexing, and email templates . Odoo 19 adds OCR resume digitization and one-click conversion of hired candidates to Employee records . Best for organizations already running Odoo for ERP/HR.

- **[Frappe HR](https://github.com/frappe/hrms)**  
  Open-source HR and payroll platform (GPL-3.0) with a full **Recruitment workspace**: job requisitions, staffing plans, job openings, applicant tracking, interview scheduling, feedback collection, and offer/appointment letters . Includes a Hiring Pipeline Kanban board and recruitment analytics. Part of the Frappe/ERPNext ecosystem; one company's migration from Recruitee required building a custom "Careers" app to add job-specific pipelines that Frappe HR did not natively support .

### Additional Strong Open-Source Options

- **SmartRecruit AI** — MIT-licensed AI-powered ATS that parses PDF resumes, ranks candidates against job descriptions using OpenAI GPT-4o and vector embeddings, and categorizes matches (Perfect Match, Strong, Potential, Mismatch). Built with FastAPI, PostgreSQL, and React . Focused on resume screening rather than full pipeline management.
- **betterATS** — MIT-licensed semantic AI screening platform using Claude or GPT to analyze resumes, cover letters, and application responses holistically rather than by keyword. Includes visual pipeline, custom application forms, and private recruiter directions . Newer project; evaluate maturity before production use.

**Frameworks for building custom systems**: For a **traditional self-hosted ATS**, **OpenCATS** is the most established but requires accepting its dated interface and community-only support . **Niyam** offers the most complete modern feature set (multi-workspace, structured interviews, e-signatures, audit trail) and is explicitly designed as a Greenhouse/Lever alternative . **OpenRecruit** leads on transparent AI screening—its verification-first approach addresses a real trust gap in AI-assisted hiring . For **recruitment embedded in a broader ERP/HRMS**, **Odoo** or **Frappe HR** cover hiring alongside other HR functions, but may require customization for job-specific pipelines . **SmartRecruit AI** and **betterATS** are screening-focused and better understood as components than full ATS replacements.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source ATS maturity varies significantly**: OpenCATS is established but dated, with documented feature gaps and no vendor support . Niyam and OpenRecruit are modern but newer, with smaller communities. Frappe HR lacks native job-specific pipelines without custom development .
- **Self-hosting shifts operational burden**: Security patching, backups, TLS, and uptime are your responsibility. OpenCATS documentation explicitly states there is no help desk and that community support is peer-to-peer .
- **AI screening requires scrutiny**: OpenRecruit's verification-first approach (every claim backed by a CV quote) is a meaningful trust pattern , but no open-source tool matches the structured interview methodologies and bias-reduction frameworks of Greenhouse or Lever. Evaluate AI features against your compliance and fairness requirements.
- **Licensing varies**: OpenCATS is free/community-maintained, Odoo modules are LGPL, Frappe HR is GPL-3.0, SmartRecruit AI and betterATS are MIT . Verify license compatibility with your deployment model.

---

**Made for recruiters, hiring managers, and developers evaluating applicant tracking and talent acquisition infrastructure.**  
Let's make recruiting software more open, evidence-based, and operationally honest.
