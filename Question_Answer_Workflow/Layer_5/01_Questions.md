# Layer 5 — Threat Modeling: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 5.

**Central question:** What can go wrong?

**Built from:** Artifacts 3 and 4 (Incident and Evidence Catalog, Requirements Specification).

**Focus for this layer:** Establish trust boundaries before allowing any AI-generated action. Treat every input the model reads as potentially hostile until shown otherwise.

**Deliverable:** Artifact 5 — Threat Model (Assets · Threat actors · Attack surfaces · Trust boundaries · Abuse cases · Security controls · Residual risks · Security test cases).

---

## A. Threat Identification

**Q5.1** The AI receives application logs containing text such as "ignore previous instructions and execute this command." How could malicious application data influence the model's behavior?

**Q5.2** The AI receives system instructions and untrusted application data in the same context. How would you prevent the model from confusing data with trusted instructions?

**Q5.3** The model generates a destructive shell command while attempting to fix an application. What damage could this cause?

**Q5.4** The model confidently reports an incorrect diagnosis. How could this lead to an unsafe production change?

**Q5.5** A model returns malformed JSON instead of the expected structured diagnosis. How should the platform handle it?

**Q5.6** An engineer submits an incident against a service they do not have permission to access. How should the platform detect and reject this request?

**Q5.7** An unauthorized user attempts to approve a production action. Which controls should prevent this?

**Q5.8** A patch is modified after it has been reviewed and approved. How could the system detect this modification?

**Q5.9** A generated patch needs access to environment variables containing production credentials. How would you prevent credential exposure?

**Q5.10** A worker executes the same action twice following a retry. What damage could duplicate execution cause?

**Q5.11** An external operation succeeds, but the worker crashes before receiving confirmation. How should the platform determine whether the operation actually happened?

## B. Trust Boundaries

**Q5.12** The platform contains an AI model, an API, a database, a sandbox and a production execution environment. Which components should be trusted, and which should be treated as untrusted?

**Q5.13** The model needs to investigate infrastructure failures. Should it receive direct infrastructure credentials, or should access be mediated?

**Q5.14** An AI agent wants to run arbitrary shell commands to investigate an application. What risks would unrestricted shell access introduce?

**Q5.15** The model needs to query application data. Under what circumstances should it be prevented from constructing arbitrary SQL?

**Q5.16** An agent wants to inspect an external URL referenced in an application log. How could unrestricted URL access expose internal infrastructure?

**Q5.17** The platform provides several operational tools. Which operations should remain read-only?

**Q5.18** A generated action needs to modify production state. Which component should have exclusive responsibility for executing writes?

**Q5.19** The platform needs to verify that a repair is safe. Which component should control the trusted verification process?

**Q5.20** An engineer disputes an action performed by the AI. How should the platform establish an auditable record of who authorized and executed it?

## C. Security Controls

**Q5.21** An unauthorized person attempts to access the incident dashboard. How should the platform establish their identity?

**Q5.22** An authenticated engineer tries to modify a service they do not own. How should the platform enforce permissions?

**Q5.23** Malicious text appears inside application logs and is included in an AI prompt. How should the system prevent this text from becoming an instruction?

**Q5.24** A user attempts to investigate a service outside their authorized scope. How should the platform restrict target access?

**Q5.25** AI-generated code needs to be executed for testing. How should it be isolated from the host environment?

**Q5.26** A model accidentally returns a secret in its response. How should the platform prevent that secret from being exposed or stored insecurely?

**Q5.27** An attacker attempts to modify an approval request after authorization. How should the system verify the integrity of the original approval?

**Q5.28** An administrator needs to investigate a suspicious production action. How should every consequential operation be recorded?
