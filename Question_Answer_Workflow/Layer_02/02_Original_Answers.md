# Layer 2 — Original Answers (without AI)

Source: `Transcripts/Layer_02.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Prateek.

---

## A. Environment

### Q2.1 — One organisation or many?
The initial system will serve **one engineering organisation**, meaning one company. First make sure it actually works for one organisation, in a customised way, instead of making it general. If I include multiple independent organisations right now, there are a lot of other things to consider, because each company does things separately. Once v1 shows substantial results, extend it so most organisations can use it, highly customisable, like a product or tool. Usually the workflows of companies are similar, so it can be extended later.

### Q2.2 — Which languages?
v1 is about solving the big pain (80%): finding the scattered information, the task that takes the most time. Some applications rarely send alerts; some send alerts regularly, and those can be big, or noise too. So in v1, support the programming languages of the applications that **send alerts most regularly, and not only noise but the major ones as well**. The full version should support most of the languages from which alerts come.

### Q2.3 — Which deployment environments?
Same rule as Q2.2. In v1, support the infrastructure (cloud or private) that contains **the most applications sending the most alerts**, not only noise but big ones as well. That lets me find out the platform's performance and show it's useful, because engineers can relate it to the incidents they face most. Ideally both should be supported. After v1 gets approved, the main platform for that one organisation should support both, especially if applications are spread across both and both send frequent alerts.

### Q2.4 — Integrating with existing monitoring
The existing monitoring platforms are the ones sending alerts. They are responsible for **giving the alerts**, and my platform is responsible for **catching them**. When an alert comes, my platform catches it.

### Q2.5 — Data access permissions and integrations
- Some data should never even be touched: private, very sensitive data. My platform won't see that data.
- **Classify the data into groups**, and set permissions according to each group. For a highly sensitive group, access needs a permission, and it should be rare that the investigation needs it. If it isn't rare, something has to be done about permissions, because a human won't give permission every time. Even then: read mode only, no act mode, and no leakage.
- Data constantly needed for most alerts (logs, metrics, traces) must **not be a bottleneck** for the AI SRE to start the investigation.
- For all data: **read mode only**, collecting evidence only, getting context. It should not act on the data, delete it, or do anything else.

### Q2.6 — Accessing deployment history and source repositories
I'm not sure about this one. Probably through an API (or an MCP-like connection). The platform can see the deployment history in **read mode** and get its context, without acting on it. Same for the source repositories.

### Q2.7 — Real incidents or sanitized synthetic fixtures?
For **v1, use sanitized synthetic fixtures** to show it works. Then extend v1 to v2 or v3, deploy it into the organisation so it actually shows the benefits with real incidents, and keep improving it on top. Don't wait for the perfect final version before deploying.

## B. Scope

### Q2.8 — Only a CLI and HTTP API?
Yes. The first version will operate using **only a CLI and HTTP API**. v1 is for proving that the product works; I don't even know yet whether it will. Time is limited, so first show the proof, then move on to charts and dashboards. Don't waste time. What matters is proving.

### Q2.9 — Kubernetes
If the initial workload is small, the problem isn't present yet. **v1 will not use Kubernetes.** When the real working version is deployed in the organisation and people actually use it, then Kubernetes can be used. I don't know much about Kubernetes, so I'm leaving the details to Claude.

### Q2.10 — Every component as a microservice
Problems it would introduce:
- unnecessarily complex and hard to manage
- when something goes wrong, it's hard to find where exactly the error came from
- one microservice failing can make another fail; you go to the one that failed and may find nothing, so you have to investigate many microservices

It's the initial implementation, I don't know everything about my AI SRE yet, and there will be edge cases where it fails. The initial workload is small, so it **doesn't justify** it.

### Q2.11 — Training a custom model
It depends on the task. A custom model is justified when:
- the task is **highly customised**
- the task needs an **accuracy threshold that only a custom model can reach**
- in the long term it **beats the general model** and produces substantial value, so it becomes **cost-effective**, even though training costs a lot at the start

Fine-tuning, for example, is used so a small open-source model behaves and talks like us, which is useful in outreach or sales. In the end everything comes down to money: less cost and improved quality.

### Q2.12 — Own GPU infrastructure
Justified when:
- I want **very high control** over the AI SRE
- the data is **very, very sensitive**
- I want **long-term cost-effectiveness**

On the cloud, even the lower-end GPU might be too much for the workload and cost money for nothing. With my own GPU infrastructure matched exactly to the workload, I won't overpay.

### Q2.13 — Multi-tenant requirements
- **Technical:** the workflows of companies can be different. For some organisations I could miss cases where a workflow can't be implemented, or an add-on can't be applied. I have to cover those add-ons so each organisation's workflow is complete.
- **Security:** data. My AI SRE has the companies' code, so there's leakage risk, prompt injection and other AI security issues, with several organisations on it. Someone shouldn't be able to come in, do a prompt injection, and get the data handed over. I have to protect the data and meet the requirements of every company.

### Q2.14 — Restricting execution to a disposable environment
When the AI generates a repair:
1. It first tests it in a **safe, fake, made-up environment: a sandbox**.
2. It runs different tests there (the exact tests will be defined later).
3. An **independent verifier** checks whether it passed, how it passed and what it did.
4. If it fails, it goes back to the investigation **with the reason why it failed**.
5. If it passes, it goes to the human and tells every single thing it did, from investigation to everything.
6. The human, who has the experience to judge whether it did good work, approves it.
7. Then it goes to production, always with a **rollback** ready, so if anything goes wrong it can be rolled back quickly without more damage.

## C. Constraints

### Q2.15 — Bounding infrastructure spending
There will be a **hard limit**. If the cost reaches it, stop immediately. For example, with a budget of 50,000 rupees for 30 days (a random number): if on day 29 it's working on an incident and the budget is finished, it stops. Edge case: if the incident is very important, there should be a feature to **request the human to extend the budget** a bit. The hard limit prevents the budget from over-growing.
- **Unknown:** the exact budget.

### Q2.16 — Acceptable model cost per incident
- Per incident, the whole AI SRE cost should be **much less than a human** working on it. A human is paid per hour and spends a lot of time on it, time that could have gone into things that drive more revenue. So first calculate what it costs when a human fixes an incident, and the AI SRE's cost must be much less.
- For the model specifically: find out how many model calls it needs in the **worst-case scenario**, extend that a bit more, and check whether I can handle that cost per incident. If not, check how rare that kind of incident is.
- There will be a **hard limit** on total model cost. If even beyond the worst case it still costs less than a human, that's fine.

### Q2.17 — Concurrent incidents
*Not answered in the transcript.*

### Q2.18 — How long an investigation may run
First see how much time a human in that organisation spends on an investigation on average. The platform should be much faster: **at most one-third** of that time. For example, if a human takes 90 minutes, the platform gets a maximum of 30 minutes to investigate.

### Q2.19 — Model provider becomes unavailable
- There should never be just one model provider. There will always be a **backup provider**.
- Work around both providers so they **behave similarly**. First decide the behaviour I want, then work around both to get it.
- If one goes down during an incident, the backup **takes over with all the context** the first one had.
- If, very rarely, the backup is also down: if the outage looks temporary (2–3 minutes), wait and continue. If it could take days, or more than 7–8 hours, then based on the **severity and priority**, **hand off to a human with all the evidence** collected so far.

### Q2.20 — Fixed requirements vs assumptions
- **Requirements** are things that **must be there**, things I definitely know and don't even have to ask about. Mostly they make sure the AI doesn't damage anything or perform actions that harm the company. For example: "it should never change the data".
- **Assumptions** are things I **assume so I can proceed with the design**. For example: I'll check the history, so I have to assume history exists, or the design breaks.
- Put in a funny way: **if an assumption turns out false, my design breaks; if a requirement is ignored, the company breaks.**

## D. Decisions and Assumptions

### Q2.21 — A decision vs the assumption behind it
Keep a **separate notebook**. Write the **assumptions separately**, then the **decision** reached after the assumption, and the **reasoning**: why I decided this, and why I took this assumption.

### Q2.22 — Assumptions that could invalidate the architecture
- Some assumptions are **easily replaceable**. If a specific model's availability turns out false, there will be other models in the market, and I can work around them to behave like the previous one. The component's brand changes, but the design stays the same. That kind of assumption doesn't affect the architecture.
- Other assumptions the **whole design depends on**. For example, if the company doesn't log its data and my system depends on that data for everything, I can't do anything at all. **That type of assumption can invalidate the architecture** if it changes.

### Q2.23 — Recording unresolved decisions
Make a **decision log**, a diary separate from the conversation log:
- Record **every** decision, not just the unresolved ones: the decision and the **reason** behind it.
- **Owner** is me.
- A column for **resolved or unresolved** (yes / no).
- A column for the **condition required to validate** it. Leave it blank for things that are surely requirements.
- Claude can decide the exact format.
