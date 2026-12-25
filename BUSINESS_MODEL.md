# Business Model: FUTMINNA Campus Transit

## 1. The Two Business Models

### Open-Core Model
The core platform is open source. The basic features, such as the shuttle tracking API, live location updates, ETA calculation, and the basic mobile client, are free to use, modify, and self-host. Advanced enterprise features, such as single sign-on (SSO), audit logs, and high-availability clustering, are sold under a commercial license. The university installs and runs the software on its own servers.

### Managed SaaS Model
The software remains open source, but the project runs and maintains a hosted version for universities. The university pays a subscription for hosting, uptime guarantees (SLA), technical support, updates, and customization. The university does not need to run servers or employ system administrators.

## 2. Advantages and Disadvantages

| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| **Advantages** | Universities control their data. Lower recurring cost once installed. Strong community adoption because the core is free. | No servers or IT staff needed. Faster setup. The provider handles updates and security patches. Predictable subscription cost. |
| **Disadvantages** | Universities need technical staff to install and maintain it. Upfront setup effort. Enterprise features can feel like a paywall to some users. | Ongoing subscription cost. Data is hosted by the provider. Depends on reliable internet and the provider's continued operation. |
| **Revenue predictability** | Irregular, tied to license sales. | Regular, tied to subscriptions. |
| **Support burden on project** | Lower. Universities handle their own deployments. | Higher. The project must run infrastructure and respond to incidents. |

## 3. Suitability for Nigerian Universities

Most Nigerian universities face three constraints: limited budgets, unreliable power and internet, and small or overstretched IT departments. These constraints affect the two models differently.

Open-Core requires a university to employ or train staff who can deploy and maintain the system, and to pay for local servers, power backup, and connectivity. Many universities would struggle with this, although larger or better-funded institutions could manage it.

Managed SaaS removes the need for local infrastructure and technical staff, so the university only needs to pay a subscription. Hosting in a data centre with stable power is more reliable than a campus server. The main concerns are cost in naira relative to dollar-priced hosting, and whether universities are comfortable with student location data being stored off campus. These concerns can be addressed through naira-denominated pricing and a clear data protection policy.

## 4. Recommendation: Managed SaaS

I recommend the **Managed SaaS model** for Nigerian universities, for three reasons:

1. **It matches the capacity of the target customers.** Most universities do not have the IT staff or power infrastructure needed to self-host reliably. A managed service means the university buys a working system rather than a technical project.
2. **It provides a clearer and more reliable revenue stream.** Subscriptions fund ongoing development and hosting, which matters for a project that needs continuous maintenance to remain secure and useful.
3. **It still keeps the software open.** Because the code remains public, universities keep the freedom to inspect, audit, and self-host if their situation changes. The business earns money from service quality, not from locking the software away.

To keep this model fair, the project will publish its pricing, and any security fixes will be released publicly and never held back for paying customers.

## 5. Revenue Generation and Sustainability

Revenue comes from the following sources:

- **Annual subscriptions per university**, covering hosting, uptime guarantees, and support. Pricing is tiered by number of shuttles and students served.
- **Onboarding fees** for setting up the system and integrating it with existing university systems.
- **Custom integrations** for universities that need features such as timetable or student record integration, charged separately.
- **Training** for university transport staff and IT teams.

Illustrative figures (replace with your own assumptions): if a university pays a yearly subscription of ₦[amount] and the project signs [number] universities in its first year, the revenue covers hosting costs of ₦[amount] and developer time of ₦[amount].

Sustainability depends on three things:

- **Keeping costs low**, by using affordable hosting and automating deployments and updates.
- **Diversifying revenue**, so the project does not depend on a single university or grant.
- **Building a community of contributors**, so bug fixes and features come from more than the core team.

## 6. Protecting Intellectual Property While Maintaining Community Trust

**Licensing.** The core code is released under the **GNU AGPLv3** license. AGPLv3 is a copyleft license, which means anyone who modifies the software and runs it as a network service must also publish their changes. This prevents a competitor from taking the code, adding closed features, and offering it as a rival hosted service without sharing their improvements. Organisations that do not want to comply with AGPLv3 can buy a commercial license.

**Trademark.** The project name "FUTMINNA Campus Transit" is protected as a trademark, so forks must use a different name. This protects the service's reputation and prevents confusion among universities.

**Community trust.** Protection alone is not enough, so the project commits to the following:

- The free core is fully usable and never removed or made worse to push customers toward paid features.
- Security fixes are always released publicly and to all users.
- Pricing and service terms are published openly.
- The roadmap is public, and contributors are invited to shape it.
- Contributors keep credit for their work, and the governance documents (CONTRIBUTING.md and CODE_OF_CONDUCT.md) describe how decisions are made.

These commitments show that the business earns money from running a reliable service, not from restricting access to the software.

## 7. Key Risks

- **Low adoption by universities.** Mitigation: start with one or two pilot universities and gather feedback before expanding.
- **Dependence on one funder or customer.** Mitigation: diversify revenue as described above.
- **Data protection concerns.** Mitigation: publish a data protection policy, store data in-country where possible, and minimise the location data collected.