---
id: ai-2026-law-ethics-governance
title: "AI Without the Hype - Law, Accountability, and Secure AI Adoption"
team: red-blue
domain: artificial-intelligence
section: ai-governance
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "ai-act",
    "ai-literacy",
    "governance",
    "gdpr",
    "shadow-ai",
    "human-oversight",
    "bias",
    "deepfake",
    "raci",
    "adkar",
    "risk-management",
    "compliance",
  ]
difficulty: medium
shortDescription: "A practical mental model for responsible AI use: from risk classification and transparency to data protection, human oversight, bias, AI policies, deployment accountability, and change management."
updatedAt: "2026-10-22"
---

# AI Without the Hype - Law, Accountability, and Secure AI Adoption

## Why I am writing this note

For a long time, the main question about AI was:

> What else can we automate with it?

Today, there is another question that matters just as much:

> Who deals with the consequences when the system gets something wrong?

If I use a model to polish an email, the risk may be fairly small.

If I use the very same model to evaluate job applicants, draft credit decisions, speak to customers, or let an agent modify production data, that is an entirely different situation.

The model has not changed.

**The use case, data, permissions, and cost of failure have.**

I want to understand:

- when AI is simply a tool supporting an employee,
- when its use becomes a regulatory concern,
- which AI-generated content actually needs disclosure,
- why an enterprise subscription does not automatically solve confidentiality,
- how to build human oversight that means more than clicking "Approve",
- where discriminatory outcomes come from,
- how to reduce Shadow AI without pretending it does not exist,
- and how to deploy AI systems with real ownership and accountability.

**My core mental model: AI risk does not live only inside the model. It lives throughout the process in which that model operates.**

---

# AI Act - the law looks at the use case

It is easy to make the mistake of assigning a single risk level to a model's name.

> ChatGPT is safe. That other model is risky.

Not quite.

Under the AI Act, what primarily matters is **the intended purpose of the system and the context in which it is used**.

```text
THE SAME MODEL
     |
     +--> drafting an email                --> usually low risk
     |
     +--> customer-facing chatbot          --> transparency duties
     |
     +--> screening applicants             --> potentially high risk
     |
     +--> prohibited practices targeting   --> unacceptable use
          people
```

I cannot assess compliance from the statement "we use Gemini" or "we run a local LLM".

I need to understand the process.

## Four practical risk levels

### Unacceptable uses

These are prohibited practices under Article 5 of the AI Act.

They include certain forms of manipulation that exploit people's vulnerabilities, social scoring, some uses of emotion recognition in workplaces and education, and certain types of biometric identification and categorisation.

One important distinction: **not every sentiment analysis of text qualifies as emotion recognition under the AI Act**. Definitions, underlying technology, context, and exemptions matter.

### High risk

Typical areas include:

- screening resumes and evaluating job applicants,
- monitoring employees, making promotion decisions, or allocating work,
- certain assessments of creditworthiness,
- some systems used in education, essential services, and critical infrastructure.

High risk does not mean automatically prohibited.

It means the system may need much stronger safeguards, documentation, and oversight.

### Transparency-related risk

Think of customer-facing chatbots, synthetic voices, deepfakes, and certain AI-generated public communications.

Where Article 50 applies, people need understandable information about the interaction or content they encounter.

### Minimal risk

Drafting notes, translating, improving writing, summarising, and other routine office tasks.

But minimal risk under one classification **does not erase obligations under the GDPR, trade-secret rules, or internal security policies**.

---

# Roles - who builds, deploys, and uses AI?

The AI Act distinguishes several roles across the ecosystem.

A **provider** develops an AI system, or places it on the market or puts it into service under its own name or trademark.

A **deployer** uses an AI system under its authority in a professional or organisational setting.

There are also importers, distributors, and individuals affected by the system.

```text
MODEL / SERVICE PROVIDER
           |
           v
COMPANY DEPLOYING AN ASSISTANT
           |
           v
EMPLOYEE / CUSTOMER / APPLICANT
```

I need to separate the **provider of the model** from the **provider of the complete system**. A company building a branded service on somebody else's API may become a provider of the AI system.

But configuring a model, or merely pasting information into a chat, does not automatically turn a deployer into a provider. Significant modifications, rebranding, and changes to intended purpose require a case-specific legal assessment, especially under Article 25.

Questions I want to start with:

1. What is the product: the model, an application, or a complete workflow?
2. Who offers it and under whose brand?
3. Who decides its purpose and controls its use?
4. Has anyone changed its intended purpose?
5. Who is affected by the outputs and decisions?

**The same organisation may be a deployer in one process and a provider in another.**

---

# AI Literacy - training must match the role

AI literacy is not about writing an impressive prompt.

It means recognising when a tool is useful, where it may fail, which data it can process, and when a problem must be escalated.

Article 4 of the AI Act requires measures supporting AI literacy among people using AI systems within an organisation.

I cannot imagine handling this effectively with one generic course for everybody.

Accounting, HR, marketing, developers, and the SOC face different risks.

| Role           | What they need to understand                             | Useful evidence               |
| -------------- | -------------------------------------------------------- | ----------------------------- |
| Every employee | model limitations, data classes, reporting errors        | short scenario-based test     |
| Process user   | verifying outputs, hallucinations, dependence on sources | exercise using an actual case |
| HR             | bias, profiling, evaluating candidates                   | case analysis                 |
| Marketing      | deepfakes, disclosure, image rights                      | correct publication decision  |
| IT / security  | integrations, logs, retention, permissions, vendors      | tool and configuration review |
| Process owner  | oversight, exceptions, escalation, metrics               | simulated escalation          |
| Management     | accountability, risk appetite, policy, funding           | documented approval           |

Sending a webinar invitation is not proof that the organisation manages AI competence effectively.

I would keep the date, scope, training version, target group, and evidence that an exercise was completed.

**AI awareness is the starting point. Competence means being able to apply that knowledge in your own workflow.**

---

# Article 50 - machines detect, people understand

A common oversimplification:

> Everything AI has touched must be labelled.

That is not how I want to think about it.

I need to distinguish **machine-readable marking** from **human-facing disclosure**.

```text
AI GENERATOR
    |
    +--> technical provenance marker
    |    (e.g. metadata / watermark)
    |
    v
PUBLISHING ENTITY
    |
    +--> assess context and disclosure duties
    |
    v
AUDIENCE
         understands the nature of the content
```

C2PA / Content Credentials can help record the origin and edit history of a file. Other mechanisms, including invisible watermarks, also exist.

I should never assume:

- every tool will embed metadata,
- social platforms will preserve it,
- technical marking always replaces visible disclosure,
- an AI text detector proves who wrote something.

## Chatbots and voicebots

When a system interacts directly with a person and the conditions of Article 50 apply, the person should receive clear information early enough.

For example:

> You are chatting with an AI assistant. You can request a human representative if you need one.

I do not bury that information on page thirty of the terms of service.

## Deepfakes - the appearance of authenticity matters

When assessing a potential deepfake, I ask:

1. Was the image, audio, or video generated or manipulated using AI?
2. Does it resemble an existing person, object, place, entity, or event?
3. Could it falsely appear authentic or truthful?

Examples:

- A person dressed as a knight fighting a dragon: most viewers will understand it is fiction.
- A realistic picture of that person inside a destroyed office: it might be mistaken for real incident evidence.
- A synthetic image of a CEO endorsing a product: it might imply genuine approval.

A label does not solve every problem.

**An AI disclosure does not legalise the use of someone else's likeness or misleading advertising.**

## Text is a separate case

Not every email, product description, or AI-edited social post requires a label under Article 50.

What matters includes whether the text is published to inform the public on matters of public interest, along with the exception involving human review or editorial responsibility.

I would not reduce this to a mechanical keyword test.

I ask:

- Was the text generated or manipulated by AI?
- What is the publication's purpose?
- Does it concern a matter of public interest?
- Who performed the editorial review?
- Who takes responsibility for the final result?

**I need to be able to justify the disclosure decision, not just click "AI modified".**

---

# Publication decision record - small form, significant value

I want a simple audit trail:

```yaml
material_id: PUB-2026-014
type: video
tool: ai-generator
scope_of_use: synthetic_narrator_voice
is_deepfake: pending_assessment
public_interest: false
disclosure_required: pending_assessment
consents_and_licences: verified
editorial_review: publication_owner
evidence: post_publication_screenshot
```

This is not a magic compliance form.

It simply means that three months later I will not have to ask:

> Who published this, and why did they decide a label was unnecessary?

If an agency or freelancer creates the content, the contract should establish who declares which systems were used, obtains consent, adds labels, and checks the actual published result.

---

# GDPR and confidentiality - don't ask only what the model remembers

Pasting information into an AI system is not just a neutral copy-and-paste operation.

I am handing content to a specific service with its own infrastructure, retention policies, logs, integrations, and subprocessors.

```text
EMPLOYEE
   |
   +--> prompt
   +--> attachment
   +--> conversation history
   |
   v
AI SERVICE
   |
   +--> model
   +--> logs / retention
   +--> integrations / subprocessors
   +--> processing location
   |
   v
OUTPUT / EXPORT / FURTHER PUBLICATION
```

Four questions:

1. **What am I submitting?** Personal data, trade secrets, code, customer information?
2. **Who receives it?** Which service, subscription, and contractual terms?
3. **What happens next?** Retention, administrator access, training, logs, exports?
4. **Am I allowed to do it?** Lawful basis, contracts, corporate policies, sector-specific obligations?

## Consumer accounts, business plans, and APIs

These are not three levels of magic. They are different contractual and technical arrangements.

| Area                      | Personal account              | Business plan / API              |
| ------------------------- | ----------------------------- | -------------------------------- |
| Organisation's control    | often limited                 | potentially configurable         |
| Training on customer data | depends on terms and settings | often governed by separate terms |
| Retention                 | service-dependent             | may offer configuration options  |
| SSO / logs / auditing     | often limited                 | commonly available               |
| Data processing agreement | must not be assumed           | verify the documents             |

I cannot assume **"enterprise means nothing is ever stored anywhere"**.

Before deployment, I read the actual terms for the particular product and plan.

## GDPR questions that never go away

- What is the lawful basis for processing?
- Do we need all these data?
- Can we anonymise or pseudonymise them?
- Who is the controller and who is the processor?
- Do we have an appropriate data processing agreement?
- Where are data transferred, and on what legal basis?
- What is the retention period?
- Is a Data Protection Impact Assessment (DPIA) needed?
- Must the individual be informed that AI is involved?
- Are we approaching automated individual decision-making under Article 22 GDPR?

One more thing: a model trained on personal data does not automatically become anonymous simply because it does not display that data verbatim.

## Trade secrets and rights to outputs

There are two different questions:

> Am I allowed to submit the input data?

And:

> Am I allowed to use, publish, or sell the output?

Copyright, source-material licences, similarity to existing works, and the possibility of copyright protection for generative outputs all require separate analysis.

**Permission to use a tool is not permission to feed it any data I like.**

---

# Human oversight - a human signature does not fix a bad decision

"A human approved it" sounds reassuring in a procedure.

But what does it really mean?

If that person lacks time, competence, information, or the authority to refuse, their involvement may be purely decorative.

## Human in the Loop

```text
AI PREPARES AN OUTPUT
         |
         v
HUMAN REVIEWS IT
     /       \
  ACCEPT    REJECT / EDIT
     |
     v
  EXECUTION
```

Useful for decisions with a high cost of failure, especially when the resulting action is difficult to reverse.

## Human on the Loop

```text
AGENT --> actions --> logs and metrics
                            |
                            v
                          HUMAN
                            |
                            v
                       STOP / ESCALATE
```

Useful when there are many operations, provided the organisation has effective monitoring and the ability to stop the system.

## Human out of the Loop

Full autonomy.

I do not see it as a goal in itself.

My main question is:

> Can I detect a bad decision soon enough and contain its consequences?

## Three traps

**Automation bias** - the model gets things right repeatedly, so people stop questioning it.

**Approval fatigue** - dozens of permission prompts teach users to click "Allow" without thinking.

**An imaginary kill switch** - documentation says a stop mechanism exists, but nobody knows how to use it or has permission to do so.

Oversight works only when a person can actually:

- understand the model's limitations,
- inspect uncertainty and relevant source information,
- reject the output,
- correct the decision,
- escalate the problem,
- stop the system.

**Human oversight is not an organisational label. It is the ability to intervene effectively.**

---

# Accountability and escalation - every stage needs an owner

When a chatbot invents a returns policy, the customer does not need to know which model produced the answer.

They see the company that made the statement.

When an AI ranking becomes the de facto basis of a decision, having a human formally involved may not be enough to resolve concerns about automated decision-making.

So I design an escalation path:

```text
USER
   |
   v
PROCESS OWNER
   |
   v
IT / SECURITY / DPO / COMPLIANCE
   |
   v
PERSON AUTHORISED TO SUSPEND DEPLOYMENT
```

For every escalation level, there should be:

- an accountable person or function,
- a contact channel,
- a response time,
- a clear decision scope,
- authority to suspend the process.

Example record:

```yaml
use_case: UC-2026-014
process: drafting_customer_complaint_responses
oversight:
  mode: human_in_the_loop
  owner: customer_service_manager
  approval: before_sending_to_customer
  escalation: security_and_compliance
  stop_conditions:
    - disclosure_of_another_customers_data
    - unverified_financial_promise
    - missing_required_sources
logging:
  - case_identifier
  - system_version
  - approved_output
  - approving_person
```

I do not need to keep every prompt forever. Logging must be proportionate to risk, retention obligations, and privacy requirements.

---

# AI Bias - discrimination does not need to be written into a prompt

A model does not need an explicit instruction to:

> Discriminate against this particular group.

It may simply learn from historical decisions that were biased in the first place.

Or it may perform well for most users but poorly for a group barely represented in the test data.

## Where bias comes from

```text
HISTORICAL DATA
       |
       v
SAMPLING AND LABELS
       |
       v
MODEL / OPTIMISATION METRIC
       |
       v
THRESHOLDS AND BUSINESS RULES
       |
       v
INTERFACE / HUMAN DECISION
```

Examples:

- a recruitment system reproduces an employer's historical preferences,
- a model scores otherwise comparable resumes differently after a name change,
- speech recognition performs worse for a particular population,
- a chatbot is unusable with a screen reader,
- a company replaces a traditional support channel with a system some customers cannot access.

One overall accuracy score is not enough.

## How I would test it

1. Identify which groups and scenarios could be disadvantaged.
2. Create comparable test cases.
3. Change one meaningful variable at a time wherever feasible.
4. Compare outputs and error rates between groups.
5. Verify that decisions can be challenged or corrected.
6. Repeat tests after changes to the model, prompt, data, or decision threshold.

Some tests may require sensitive information about protected groups. I must not collect or process that information without an appropriate lawful basis and safeguards.

**Fairness does not mean making the same number of mistakes for everybody. It means actively identifying and reducing unjust outcomes.**

---

# Accessibility - security also matters for people outside the "average"

It is easy to build an excellent chatbot for someone who:

- types fluently,
- has a recent smartphone,
- understands technical messages,
- can explain a problem in a single prompt.

But what about a customer without a smartphone? Someone with a disability? Someone who makes spelling mistakes or needs to speak to another human?

I do not just test whether the answer is correct. I test whether the user **can enter the workflow and complete it in the first place**.

Practical questions:

- Does the system work with a keyboard and screen reader?
- Are AI disclosures easy to understand?
- Is another contact channel available?
- Does the user know how to challenge an incorrect decision?
- Can the model handle less common language patterns and communication styles?

**A system that works for 90% of users may still exclude precisely the people who need help the most.**

---

# Shadow AI - when the company has no official tool, but the work still needs doing

Shadow AI means using AI tools without the organisation's knowledge or approval.

It often does not begin with malicious intent.

It begins with:

> I need a summary of these documents by tomorrow, and the company hasn't given me a tool.

The employee opens a personal AI chat.

Pastes the documents.

Gets a result.

The task is done.

But the organisation may have no idea where the information went.

```text
NO APPROVED TOOL
         |
         v
PERSONAL ACCOUNT / UNKNOWN EXTENSION
         |
         v
COMPANY DATA OUTSIDE THE CONTROLLED WORKFLOW
         |
         v
NO VISIBILITY, RETENTION CONTROL, OR AUDIT
```

## Why blocking everything is not enough

If the underlying need remains unresolved, employees will find workarounds.

I need two things simultaneously:

**Technical controls**, such as identifying known applications, browser extensions, uploads, sign-ins, and traffic to AI services, within technical and legal limits.

**An organisational alternative**: approved tools, a clear catalogue of permitted uses, and a fast way to request a new tool.

Important: a connection to an AI-related domain in a log does not prove that a confidential document was uploaded. That is a lead to investigate, not conclusive evidence of an incident.

---

# AI inventory - you cannot govern what you do not know exists

I cannot control a system the organisation does not even know about.

The inventory must describe the **specific tool, subscription, use case, and owner** - not just the vendor's name.

| Field                 | Why it matters                                |
| --------------------- | --------------------------------------------- |
| Name and subscription | product editions may have different terms     |
| Use case              | risk depends on intended use                  |
| Owner                 | somebody must perform reviews                 |
| Data classification   | determines what may enter the system          |
| Location / retention  | where and how long data are processed         |
| Vendor and agreements | contractual compliance                        |
| Status                | approved, restricted, blocked, review pending |
| Review date           | approval is not permanent                     |

Example:

```yaml
id: TOOL-007
name: meeting_notes_assistant
plan: enterprise
owner: operations_team
purpose: summarising_internal_meetings
data_class: internal
status: conditionally_approved
conditions:
  - no_recordings_containing_sensitive_data
  - company_managed_accounts_only
  - retention_settings_must_be_verified
review: 2027-01-22
```

---

# Data classification - employees need to know what they can paste

"Be careful with data" does not answer any operational question.

I need a decision matrix.

| Data class        | Examples                                                | Default rule                                       |
| ----------------- | ------------------------------------------------------- | -------------------------------------------------- |
| Public            | published policies, public offers                       | usually allowed in approved tools                  |
| Internal          | draft instructions, internal notes                      | approved accounts and plans only                   |
| Confidential      | code, contracts, customer operations data               | separate approval, vendor and control review       |
| Highly restricted | sensitive data, credentials, keys, critical information | deny by default; formally approved exceptions only |

This is **an example policy**, not universal legislation. The actual matrix depends on the organisation and the data involved.

```text
WHAT DATA CLASS IS THIS?
           |
           v
IS THIS TOOL APPROVED FOR THAT CLASS?
           |
        YES / NO
        |     |
        v     v
       USE   ANONYMISE / CHOOSE ANOTHER TOOL / REQUEST EXCEPTION
```

---

# AI policy - I do not want a document nobody knows how to use

A policy filled with statements such as "exercise appropriate caution" does very little.

A useful policy answers an employee directly:

1. Do these rules apply to my work?
2. Which tools may I use?
3. Which data may I not submit?
4. Who verifies the output?
5. Which actions require approval?
6. When must AI involvement be disclosed?
7. How do I report an error or request a new tool?
8. Who owns the policy, and when is it reviewed?

A vague rule:

> Do not enter sensitive data into AI.

An operational rule:

> Check the data class before submitting a file. Tools on list A may process only public and internal data. Confidential data require approval by the information owner and a tool from list B. Credentials are prohibited.

I can actually test compliance with the second rule.

## Tool approval workflow

```text
REQUEST
    |
    v
USE CASE AND DATA DESCRIPTION
    |
    v
RISK AND VENDOR ASSESSMENT
    |
    v
CONDITIONS OF USE / DECISION
    |
    v
ENTRY IN THE INVENTORY
    |
    v
PERIODIC REVIEW
```

Not every tool needs the same heavyweight review.

A simple public-data use case may take a fast track. A system handling confidential data or affecting people's rights requires much closer scrutiny.

## Vendor assessment

I check:

- whether customer data are used for model training,
- retention of prompts, files, and logs,
- subprocessors and processing locations,
- SSO / MFA / RBAC,
- encryption,
- data export and deletion capabilities,
- audits, certifications, and reports,
- incident handling procedures,
- model versioning and change notifications,
- rights to both inputs and outputs.

ISO/IEC 42001 provides a framework for systematic AI management. I view it as a continuous-improvement model, not a promise that nothing will ever go wrong.

```text
PLAN --> DO --> CHECK --> ACT
  ^                         |
  +-------------------------+
```

---

# RACI - who actually owns the deployment?

A painfully familiar situation:

> IT says the business made the decision. The business says IT approved the tool. Security learns about it after deployment.

That is not a model problem.

That is an accountability problem.

RACI separates:

- **R - Responsible:** does the work,
- **A - Accountable:** ultimately owns the outcome and decision,
- **C - Consulted:** provides input before the decision,
- **I - Informed:** receives relevant information.

Each task should have **one clearly assigned A**, although there may be several Rs.

Example RACI:

| Task                       | Business | IT  | Security | DPO / Compliance | Management |
| -------------------------- | -------- | --- | -------- | ---------------- | ---------- |
| Define need and goals      | A/R      | C   | C        | C                | I          |
| Architecture assessment    | C        | A/R | C        | C                | I          |
| Security assessment        | C        | R   | A        | C                | I          |
| Personal-data assessment   | C        | C   | C        | A/R              | I          |
| Go-live decision           | A        | R   | C        | C                | I          |
| Process quality monitoring | A/R      | R   | C        | C                | I          |
| Major escalation           | R        | R   | R        | C                | A          |

This is an illustrative matrix, not a universal assignment of legal duties. It needs to match real authority and responsibilities.

**If nobody has the A, the deployment already has a problem before the first prompt.**

---

# Change management - buying accounts does not create adoption

Buying licences is easy.

Making technology useful within real processes is much harder.

A company might own 500 seats and have 50 active users.

But it might also have 500 active users generating twice as many mistakes.

Activity alone is not enough.

## ADKAR

The ADKAR model helps me understand change from the employee's perspective:

**Awareness** - I understand why the change is needed.

**Desire** - I want to participate.

**Knowledge** - I know how to use the solution.

**Ability** - I can actually perform the task.

**Reinforcement** - I have the reasons and support needed to sustain the new behaviour.

```text
I KNOW WHY
    |
    v
I WANT TO
    |
    v
I KNOW HOW
    |
    v
I CAN DO IT
    |
    v
I USE IT CORRECTLY AND CONSISTENTLY
```

A rollout that ends at "Knowledge" - a webinar about features - misses much of the challenge.

## Pilot

I start with a limited workflow.

For example:

- one team,
- 5-15 people,
- an identified process owner,
- a mix of enthusiasts and sceptics,
- a measurable goal and pre-rollout baseline,
- appropriate safeguards,
- regular reviews of errors.

## What I measure

Not only:

> How many people clicked the AI button?

But also:

- activation and frequency of use,
- task completion,
- time saved,
- output accuracy,
- number of corrections,
- complaints and escalations,
- tool costs,
- user satisfaction,
- cases of misuse.

```text
LICENCES
   |
   v
ACTIVE USERS
   |
   v
REPEATED USE
   |
   v
CORRECTLY COMPLETED TASKS
   |
   v
REAL VALUE FOR THE PROCESS
```

I do not want to scale a deployment if usage increases while quality declines.

## The 30-60-90 plan

**Days 0-30:** define the process, measure a baseline, identify risks, and select the pilot group.

**Days 31-60:** run the pilot, collect results, and improve rules and training.

**Days 61-90:** evaluate the impact and decide whether to scale, revise, or stop.

An AI champion does not have to be the best prompt engineer in the company. Understanding colleagues' work and being able to help them matters more.

---

# Practical deployment workflow - from idea to control

I want one consistent flow I can reuse regardless of vendor or model.

```text
BUSINESS NEED
       |
       v
USE CASE AND OWNER
       |
       v
DATA + FLOWS + ROLES
       |
       v
AI ACT + GDPR + SECURITY REVIEW
       |
       v
RACI + POLICY + OVERSIGHT
       |
       v
PILOT + AI LITERACY
       |
       v
QUALITY + METRICS + INCIDENTS
       |
       v
DECISION: SCALE / CHANGE / STOP
       |
       v
PERIODIC REVIEW
```

## Pre-deployment checklist

- [ ] I understand the problem and can define a correct result.
- [ ] I know whether AI adds value over simpler automation.
- [ ] I know the process owner and users.
- [ ] I know the system provider, subscription, and terms.
- [ ] I mapped data flows and classifications.
- [ ] I assessed use-case risk and applicable obligations.
- [ ] I checked GDPR, retention, and agreements.
- [ ] I defined permissions for the tool or agent.
- [ ] I defined what a human must review.
- [ ] There is an escalation path and a way to stop the system.
- [ ] I can show who approved the deployment.
- [ ] People were trained for their actual roles.
- [ ] I will measure quality, not just prompt counts.
- [ ] The tool is included in the inventory.
- [ ] A reassessment date has been scheduled.

---

# Common pitfalls

- Confusing a model's perceived risk with the risk of a specific use case.
- Assuming every AI-generated text needs the same kind of label.
- Treating C2PA markers as infallible truth detectors.
- Assuming an enterprise plan automatically guarantees GDPR compliance.
- Assuming local models carry no security risks.
- Building an HR system on historically biased decisions.
- Treating a clicked "Approve" button as meaningful human oversight.
- Banning all AI tools without offering employees approved alternatives.
- Writing a policy that cannot be applied in everyday work.
- Having no owner, inventory, logs, or escalation path.
- Scaling based solely on the number of active accounts.
- Treating a certificate or standard as a substitute for working safeguards.

---

# Good practices

- Assess AI at the **use-case level**, not by model name.
- Separate the model provider, system provider, and deployer roles.
- Base content disclosures on context, legal obligations, and publication responsibility.
- Control access to data according to classification and business need.
- Document the vendor, plan, retention rules, and data-use terms.
- Measure bias across realistic scenarios and user groups.
- Match human oversight to the cost and reversibility of mistakes.
- Give process owners actual authority to suspend a system.
- Write concise, enforceable policies and tool approval procedures.
- Maintain an inventory and review it after significant changes.
- Design AI Literacy training for specific roles.
- Start with a pilot and measure both benefits and harms.

---

# My mental shortcut

For traditional applications, I ask:

> What data does this system process, what functions does it expose, and who can access them?

For AI, I need additional questions:

> How is the output produced? How much weight will a human give it? Which decisions or actions does it trigger? Is it fair to different users? Can I detect and stop a mistake?

The model itself may be technically excellent.

And the overall process may still be badly designed.

That is why **AI governance is not an optional extra bolted onto deployment. It is part of the architecture.**

---

# One sentence I want to remember

**The more decisions and actions we delegate to AI, the more we need not only better models, but better data, clear accountability, effective controls, and people who know when to tell the system to stop.**
