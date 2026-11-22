# Layer 5 — Original Answers (without AI)

Source: `Transcripts/Layer_05.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Prateek.

---

## A. Threat Identification

### Q5.1 — Malicious text in application logs
- If the data contains influencing text, the model can read it and potentially act on it. That can be very dangerous.
- So there has to be a clear separation between what goes in as instructions and what is only data, which the model must not act on.

### Q5.2 — System instructions and untrusted data in the same context
- The system instructions are the behaviour, the prompt we give the model. The application data is what it retrieves: the logs and the evidence it checks.
- We have to make a clear distinction, clearly marking what the system prompt is, and build something around the model so it doesn't act on application data that says or suggests something.
- I couldn't think of how exactly to prevent it; I asked Claude to fill this in.

### Q5.3 — A destructive shell command
- It can delete data, do anything with the data, delete the whole application, destroy everything.
- If it happens in the sandbox, it doesn't touch the real application, so the total damage is zero. But it raises the concern of why that command is there.
- If it happens in production, it's serious. Rollbacks exist, but if it deletes data that can't be restored, it's a very big problem.
- It depends on which command it runs. It must not run it in the real application.

### Q5.4 — A confident but incorrect diagnosis
- If there's no sandbox testing and no approval, and the fix is written straight to production, the incorrect diagnosis can do a lot: the original error continues, and the extra change can bring a lot of new problems.
- This only happens without human approval and without testing, because we test first whether we solved the problem. It's the reason the sandbox and the tests exist.

### Q5.5 — Malformed JSON instead of the structured diagnosis
- First, try again. Remove that output, but save it and record the step.
- If it produces malformed JSON again, the problem must be in the context. Give the whole context to an external, independent model, explain the situation, and have it fix or remove the part of the context that causes it. Then feed the corrected context back.
- Masking isn't needed for that, because the deterministic masking layer already hides credentials and sensitive data.

### Q5.6 — An incident submitted against a service without permission
**First answer:**
- Why would an engineer submit an incident at all, isn't that the monitoring platform's job?
- Every service has an owner. The platform keeps the owners' names, and each one has phone authentication: a notification or code comes to their phone, they confirm it, and only then can they submit. Anyone without permission is rejected.

**Later, without AI:** while answering Q5.22 and Q5.24, I worked out the permission part myself:
- Each engineer has access only to the services they own.
- The engineer logs in with their account, and the account knows how much access it has.
- The platform stops anything outside that access.
- The owner of the service is notified that someone tried to access it.

### Q5.7 — An unauthorized user tries to approve
- Use the same phone notification, and record it with the code and the message.
- I considered adding a second method (email or a message), but the phone notification is good.

### Q5.8 — A patch modified after approval
- When it's reviewed and approved, take a snapshot of it instantly.
- Keep comparing continuously. If even a single thing changes, detect it and notify the human instantly, and it doesn't go to production.

### Q5.9 — A patch needs production credentials from environment variables
- Make a copy and hide every sensitive value we don't want to give.
- The model only accesses that safe copy, so it can't see the production credentials, and the original stays in its place.

### Q5.10 — The same action executed twice after a retry
- It depends on the action.
- In the investigation, getting the same evidence twice can jump up the probability of a cause. Then the diagnosis and the fix follow from it, the test fails, and it comes back, so it's dangerous.
- In the sandbox, writing the change twice fails the test and goes back with the context, which wastes time and resources.
- In execution, I don't think there's something more.

### Q5.11 — The operation succeeded, but the worker crashed before confirmation
- Every step is saved. After the worker comes back, it can see that the information was received but not acted on, and catch up from it.
- It doesn't send the request again, because the worker crashed, not the application.

## B. Trust Boundaries

### Q5.12 — Which components are trusted
- **AI model:** untrusted. But it's built around so that, in the final platform, even if the model goes wrong the impact can't reach the business.
- **API:** if it's connected to something deterministic, it can be trusted; if it's connected to an agent, untrusted.
- **Database:** trusted. There can be malformed information in it, but a lot of work is done around databases.
- **Sandbox:** close to untrusted, because it's not exactly the production environment, but it can be trusted.
- **Production execution environment:** trusted.

### Q5.13 — Direct credentials or mediated access
- Mediated.
- Sensitive information is hidden first. If the investigation doesn't need the exact credentials, the agent is shown a copy from the deterministic layer.
- If the information is needed, ask for permission (approval). If credentials are given, delete them from its memory afterwards so they don't leak, and build things around it so nothing gets damaged.

### Q5.14 — Unrestricted shell access
- It won't be allowed.
- Unrestricted, it can do anything: delete the database, do something bad with the application or production, delete credentials. If it hallucinates, it has many possible bad outcomes.

### Q5.15 — Arbitrary SQL
- When the database has a lot of sensitive information.
- When the company doesn't allow it or isn't comfortable with it.

### Q5.16 — An external URL from an application log
- Behind the URL there could be a system that fetches all the context the model has: its system prompt and what it holds. Visiting it is like giving permission to do something.
- So the agent won't be given access to visit URLs from application logs. A lot of dangerous things can happen; it could even delete the agent.

### Q5.17 — Which operations stay read-only
- Everything that collects information: the data, the evidence, the logs, the history, the internal infrastructure. The whole investigation stays read-only.
- Read-only means only reading and collecting, never executing anything.
- The sandbox and the execution are different things.

### Q5.18 — Who executes production writes
- I don't know a lot about it. The human approves it first, then there's automated testing, CI/CD, and then it happens.

### Q5.19 — Who controls the trusted verification
- The sandbox testing is separate from the agent and can't be changed by it. It tests from all angles.
- The human gets every result and all the information, reads it, then approves.
- After that, the CI/CD testing before production.

### Q5.20 — An auditable record of who authorized and executed
- Everything is saved in a database or table that can't be modified, not even by the agent.
- It holds every step of the journey per incident, who authorized it, and the password.

## C. Security Controls

### Q5.21 — Establishing identity before the dashboard
- A list of the people who can access it.
- An app that sends a code: live access permission.

### Q5.22 — An engineer modifies a service they don't own
- Each engineer has access to the services they actually own.
- If they try a different service, there's another live permission on the phone: a password, a notification or an OTP.
- The owner of that service is notified that someone is trying to access it.

### Q5.23 — Malicious log text in the AI prompt
- The prompt is the instruction, and there must be a clear distinction between instruction and application log. Even if malicious text is in the logs, the AI knows it's only data, not an instruction.
- We build something around the model to keep that distinction.

### Q5.24 — Investigating outside the authorized scope
- For each engineer, the platform knows which applications and which scope they have access to, and it stops anything outside them.
- Or: a phone app where they log in with their account and approve with a code. The account automatically knows how much access it has.

### Q5.25 — Isolating AI-generated code for testing
- The sandbox, the closest to the real production environment. The exact version is tested there from different angles.
- It never goes directly to production to be tested there.

### Q5.26 — The model returns a secret
- A separate filter checks the response before it's given out, like the bot that checks for toxic text in customer service. It shouldn't be expensive.
- For storage: it's stored where the company's things are stored, so if that storage is insecure it's not our fault.

### Q5.27 — An approval request modified after authorization
- Same as Q5.8: a snapshot, checked continuously.
- If something changes, first notify, tell what changed, and ask for approval again. The notification goes to the service owner or the one who approved before.

### Q5.28 — Recording every consequential operation
- I've mostly answered it in the earlier questions; the idea comes from the previous artifacts.
- I asked Claude to give the full detail: how every single thing is stored from start to end, with the 5 W's and 1 H, and in which components.
