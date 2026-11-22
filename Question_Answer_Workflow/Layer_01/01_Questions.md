# Layer 1 — Problem Discovery: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 1.

**Focus for this layer:** Answers must describe people, behaviour and outcomes. Do not name any technology, framework, database, model or vendor.

**Deliverable:** Artifact 1 — Product Requirements Document (Problem statement · Target users · User journey · Core use cases · Product boundaries · Success definition · Explicit non-goals).

---

## A. Understanding the Problem

**Q1.1** An organization operates several software services, and engineers frequently receive alerts about failures. How would you identify the underlying problem that needs to be solved?

**Q1.2** Different teams experience service failures, but ownership of resolving them is unclear. How would you identify the people responsible for handling these failures?

**Q1.3** A production service goes down at 2 AM. What happens to the business, its users and the engineering team?

**Q1.4** An engineer receives an incident alert. Walk through everything they currently have to do before identifying the cause.

**Q1.5** An engineer spends hours repeatedly checking logs, metrics and deployment history. Which parts of this investigation could be automated?

**Q1.6** Some debugging decisions require experience and judgment. How would you distinguish repetitive investigation from decisions that require human expertise?

**Q1.7** Engineers take too long to resolve incidents because information is scattered across different systems. What information would they need to identify the root cause?

**Q1.8** An engineer makes an incorrect diagnosis and applies an unnecessary fix. What could happen to the application and its users?

## B. Understanding the Product

**Q1.9** Engineers receive an incident alert but have no automated mechanism to investigate it. What capabilities should a system provide immediately after an incident occurs?

**Q1.10** A debugging assistant can explain an error but cannot help resolve it. What additional capabilities would be required to move from explanation to remediation?

**Q1.11** An AI system identifies a possible fix, but applying it could affect production. Who should be responsible for authorizing that action?

**Q1.12** An AI system claims that it has repaired an application, but the application is still returning errors. How would you independently establish whether the repair worked?

**Q1.13** An AI system cannot establish the root cause because telemetry is incomplete. How should it behave?

**Q1.14** An ordinary AI debugging assistant provides suggestions, while an engineering platform can investigate, coordinate actions and verify recovery. What additional responsibilities distinguish these two products?

**Q1.15** Engineers refuse to trust an AI system with production incidents. What evidence, controls and guarantees would make them comfortable using it?

## C. Defining the Product Outcome

**Q1.16** The team has six months to build the platform, but the initial budget only supports a small implementation. Which capabilities would constitute the smallest genuinely useful product?

**Q1.17** Stakeholders want to see the platform working end to end. Design a demonstration that begins with an incident and ends with a verified recovery.

**Q1.18** Management wants to establish whether the platform is worth investing in. Which measurable outcomes would demonstrate its effectiveness?

**Q1.19** An AI system is capable of performing actions that could damage production. Which actions should the platform explicitly prohibit?

## D. The Reference Scenario

> **Reference scenario**
> - An organization operates a Python web application.
> - An engineer deploys a new version.
> - The deployment changes a configuration value.
> - The application starts returning HTTP 500 errors.
> - The monitoring system detects the incident.
>
> This scenario is used throughout the worksheet. Every later artifact must remain consistent with it.

**Q1.20** The monitoring system has detected an incident. Design the complete sequence of actions the platform should perform, from receiving the alert until the service recovers.

**Q1.21** Multiple systems contribute information during the investigation. How should the platform preserve that information throughout the incident lifecycle?

**Q1.22** Some decisions could cause irreversible production changes. At which exact points should a human become involved, and why?
