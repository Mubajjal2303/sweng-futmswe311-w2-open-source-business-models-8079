# Business Model & Sustainability Plan

**Project:** FUTMinna Campus Transit (`futminna-campus-transit-oss`), an open-source shuttle tracking API and mobile client
**Goal:** Choose a monetization strategy that keeps the platform sustainable when deployed across Nigerian universities, while protecting intellectual property (IP) and community trust.

---

## 1. Context

Campus shuttle tracking is a small product with a clear user base: students, drivers and transport units. Every university needs the same core features (live location, routes, arrival estimates), but each one needs its own deployment, branding, data and support.

Features of the Nigerian university market that shape the decision:

- **Tight, slow budgets.** Universities buy through annual budgets and procurement processes. Large up-front licence fees are hard to approve, while small recurring service fees and grant-funded pilots are easier.
- **Foreign-currency costs.** Cloud hosting and many developer tools are priced in US dollars, while customers pay in naira, so exchange-rate swings hit any hosted service.
- **Unreliable power and connectivity.** The product must work on low bandwidth and tolerate dropped connections, and campuses may prefer or need local hosting.
- **Limited in-house IT capacity.** Many universities have small IT units and prefer someone else to run and maintain the system.
- **Data protection.** Rider and driver location data is personal data under the Nigeria Data Protection Act 2023, so hosting location, access control and retention matter.
- **Strong student-developer community.** Open code lets students contribute, learn and build portfolios, which is a core source of the project's talent and goodwill.

---

## 2. The two models compared

### Model A: Open-Core

**How it works.** The core platform (basic tracking API and mobile client) is open source. Enterprise features, for example single sign-on (SSO) with the university portal, audit logs, advanced analytics and high-availability clustering, are closed or source-available and sold under a commercial licence.

**Advantages**
- Clear line between free and paid, with predictable licence revenue.
- Paid features target the customers who can afford them.
- Revenue does not depend on running servers for customers.

**Disadvantages**
- **Community tension.** Contributors may feel they are building a free base for a commercial product, and features may be held back from the open version to push upgrades.
- **Two codebases to maintain.** The open and closed parts must stay compatible, which is expensive for a small team.
- **Weak fit for the buyers.** Universities that have little budget for licences will simply use the free tier, and the features gated as "enterprise" (SSO, audit logs) are exactly the ones a university needs for compliance.
- **Contribution and licensing complexity.** To sell proprietary extensions of copyleft code, the project must own or control the relicensing rights of contributors' code, which requires a contributor licence agreement (CLA) and weakens trust.

### Model B: Managed SaaS (hosting, support and services)

**How it works.** All of the code is open source. Revenue comes from services around it: a managed, hosted deployment per university (updates, backups, monitoring, uptime), paid support under service-level agreements (SLAs), training, onboarding and custom integrations. Any university may still self-host for free.

**Advantages**
- **Matches what universities want to buy:** someone to run it, fix it and train staff.
- **Recurring revenue** that fits annual or termly budgets, and pricing can be set in naira.
- **No feature gating,** so the community can contribute to everything and trust is high.
- **Single codebase,** which keeps the maintenance burden low.
- Proven pattern in open source (Red Hat for support, Supabase for hosting).

**Disadvantages**
- **Operational costs and responsibility:** servers, uptime, backups and on-call support must be funded and staffed.
- **Currency risk** on dollar-priced cloud costs.
- **Competition risk:** because the code is free, someone else could host it. (Addressed in section 5.)
- Revenue grows with the number of institutions served, so early income is small.

### Side-by-side

| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| Source code openness | Partly closed | Fully open |
| Main revenue | Licences for enterprise features | Subscriptions for hosting, support, training |
| Community trust | Lower (risk of feature gating) | Higher |
| Fit for university budgets | Weaker (licence fees, USD-style pricing) | Better (small recurring fees, grants, naira) |
| Operational burden | Lower | Higher |
| Maintenance complexity | Two codebases | One codebase |
| Needs a CLA to relicense contributions | Yes | No |
| Revenue scales with | Number of paid licences | Number of institutions hosted and supported |
| Main risk | Contributors leave, free tier is enough | Competitors host the code, ops costs |

---

## 3. Recommendation: Managed SaaS on fully open-source code

**We recommend the Managed SaaS model**, with all code released under **AGPL-3.0-or-later** and the project name protected as a trademark.

**Why:**
1. **It sells what Nigerian universities actually lack: operations and support, not software.** Most campuses cannot easily run and secure a location-tracking service themselves, so a hosted, maintained and supported service has real value even though the code is free.
2. **It fits how universities pay.** A modest annual subscription per campus, or a funded pilot, is far easier to approve than a licence purchase. Pricing in naira shields customers from exchange-rate swings, while the project manages its own hosting costs.
3. **It maximizes community contribution.** With nothing held back, students and developers can contribute to every part of the system. That community is the project's main source of labour, testing and credibility.
4. **It is simpler to run.** One codebase, no CLA and no gated features reduce legal and engineering overhead for a small team.
5. **It keeps an exit for customers.** Any university can self-host, so no one is locked in, which makes adoption an easier decision for cautious institutions.

---

## 4. Revenue and sustainability plan

### Revenue streams

| Stream | Description | Customer |
|---|---|---|
| Managed hosting subscription | Hosted instance per university with updates, backups, monitoring and branding | University transport unit / ICT directorate |
| Support plans | Tiered SLAs: community (free), standard (business hours), priority | Universities, private operators |
| Onboarding and training | Setup, driver and admin training, rollout campaigns | Universities |
| Custom integrations | Integration with student portals, SSO, payment and ID systems | Universities |
| Grants and sponsorship | Education technology funds, civic-tech grants, open-source sponsorship, corporate sponsors | Funders |
| Optional donations | GitHub Sponsors or similar | Community |

Prices are to be validated with pilot universities before being published.

### Phased approach

1. **Phase 1, pilot (FUTMinna).** Run a free or grant-funded pilot, collect feedback and prove the system works. Build documentation so others can self-host.
2. **Phase 2, early customers.** Offer managed hosting and support to a small number of nearby universities. Use their fees to cover hosting and part-time maintainer time.
3. **Phase 3, scale.** Standardize onboarding, add support tiers, and use revenue to pay core maintainers and fund bounties for community contributions.

### Keeping costs sustainable

- Use lightweight infrastructure and efficient location-update intervals to keep hosting bills low.
- Share one multi-tenant platform across customers where data isolation allows, rather than a separate server per university.
- Keep a reserve to absorb exchange-rate swings on foreign-currency hosting costs.
- Publish a transparent budget so the community can see how money is used.

---

## 5. Protecting IP while maintaining community trust

| Concern | How we handle it |
|---|---|
| **Competitors taking the code and running a closed hosted copy** | License under **AGPL-3.0-or-later**. Its network clause requires anyone who runs a modified version as a service to offer users the source code, so a closed competing SaaS cannot be built from our code. |
| **Someone using our name** | The project name and logo are protected as a **trademark**. The code is free to fork, but forks cannot present themselves as the official FUTMinna Campus Transit or its official hosting. |
| **Clear ownership of contributions** | Contributors keep their own copyright and sign off each commit under the **Developer Certificate of Origin** (see `CONTRIBUTING.md`). This avoids the heavier CLA and keeps trust high. |
| **Bait-and-switch fears** | We commit publicly **not to relicense** to a closed licence, not to gate features behind paywalls, and to keep roadmap and governance decisions in the open. |
| **Customer data and privacy** | Universities own their data. Location data is minimized, access-controlled and retained only as long as needed, in line with the Nigeria Data Protection Act 2023. |
| **Vulnerabilities** | A responsible-disclosure policy lets researchers report issues privately so they can be fixed before publication. |
| **Contributors and the code of conduct** | `CODE_OF_CONDUCT.md` and a transparent review process (see `CONTRIBUTING.md`) keep the community safe and fair. |
| **Dependency licences** | New dependencies must be licence-compatible with AGPL-3.0, checked in every pull request (the same audit approach as in Lab 1). |

**Trade-off we accept:** because the code is fully open, we cannot stop others from self-hosting for free. We accept that, since our revenue comes from service quality, reliability and trust, not from restricting access to code.

---

## 6. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Few paying customers early on | Grant funding and sponsorship cover the pilot phase; keep costs low |
| Hosting costs rise with the exchange rate | Reserve fund, efficient infrastructure, annual price review |
| Maintainer burnout | Share maintainer roles, pay maintainers from revenue, document everything |
| Poor connectivity on campus | Offline-tolerant mobile client, small payloads, local-hosting option |
| Privacy incident involving location data | Data minimization, encryption, access controls, disclosure policy |
| A company forks and competes | AGPL-3.0 network clause, trademark, and the advantage of being the official, trusted host |

---

## 7. Conclusion

Open-Core would split the community and sell licences to buyers who cannot easily pay for them. **Managed SaaS on AGPL-licensed open code** gives universities what they need (a reliable, supported service), keeps the community fully involved, and provides recurring revenue that fits Nigerian university budgets. The AGPL licence, trademark and DCO sign-off together protect the project's IP without sacrificing the trust that open source depends on.
