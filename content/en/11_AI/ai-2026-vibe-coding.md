---
id: ai-2026-vibe-coding
title: "Vibe coding without guesswork - from idea to secure application"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "vibe-coding",
    "ai-builders",
    "agentic-engineering",
    "context-engineering",
    "requirements-engineering",
    "user-stories",
    "acceptance-criteria",
    "wireframe",
    "prototyping",
    "lovable",
    "bolt",
    "v0",
    "replit",
    "base44",
    "claude-code",
    "codex",
    "playwright",
    "axe-core",
    "wcag",
    "web-security",
    "xss",
    "broken-access-control",
    "rls",
    "supabase",
    "postmessage",
    "secrets-management",
    "slopsquatting",
    "supply-chain-security",
    "privacy",
    "gdpr",
    "technical-debt",
    "vendor-lock-in",
    "deployment",
    "monitoring",
  ]
difficulty: beginner
shortDescription: "A practical process for building applications with AI: specifications, builders, acceptance criteria, testing, accessibility, security, privacy and product maintenance."
updatedAt: "2026-12-05"
---

# Vibe coding without guesswork - from idea to secure application

## Why I am writing this note

Imagine I run a small business and need a website with a contact form. I describe the idea in a few sentences, AI generates the code, and within fifteen minutes or so I have an attractive application. The form works, the dashboard displays submissions, and everything looks professional.

Can I already send the link to customers?

I don't know. I haven't checked where the data goes, who can open the dashboard, what the application does when saving fails, or whether the model has added promises my business cannot keep. Looking like a product does not make a website a finished product.

What makes vibe coding interesting to me is precisely how it shortens the journey from an idea to a working interface. At the same time, technical decisions I once had to make consciously can now be hidden behind a single publish button.

**My mental model: AI can accelerate implementation, but it cannot take responsibility for requirements, data and product acceptance away from me.**

---

# Vibe coding versus software engineering

The term vibe coding was popularized by Andrej Karpathy in February 2025. The original approach involved describing the desired outcome, accepting model-generated changes and feeding error messages back to the model without examining the code in detail. Karpathy himself suggested it was suitable for disposable weekend projects.

I distinguish two ways of working:

| Approach | What the human does | What AI does |
| --- | --- | --- |
| Vibe coding in its literal sense | Evaluates the result on screen | Generates and fixes code |
| Vibe engineering / agentic engineering | Defines requirements, reviews changes, tests and approves | Implements, proposes solutions and assists with testing |

A non-technical person can build a prototype without knowing JavaScript syntax. They still need to determine whether the result meets their needs. A product processing user data also requires an appropriate technical review.

```text
IDEA -> USER STORIES -> REQUIREMENTS -> WIREFRAME
                                            |
                                            v
                                      SPECIFICATION
                                            |
                                            v
                                          BUILD
                                            |
                                            v
                                          TESTS
                                            |
                               +------------+-----------+
                               |                        |
                              FIX                   CHECKLIST
                               |                        |
                               +--> BUILD          GO / STOP
```

I don't start by choosing a model. First, I establish what I actually want to build.

---

# From idea to specification

## An idea is not yet a requirement

Consider a fictional small coffee roastery that wants to promote one product, help customers choose coffee through a quiz, and accept requests from cafés interested in a sample. The owner wants to see the results in a dashboard but does not need a complete online store.

Those few sentences leave many decisions open: should the form send an email or save a database record? Should the dashboard be accessible over the internet? What does a quiz result look like? Can users submit a request twice? Who will maintain the system?

Rather than letting the model guess, I first use it as an analyst.

```text
Act as a business analyst. Analyze my idea.
Ask eight questions necessary to prepare the requirements.
Group them by purpose, audience, content, data and risk.
Do not implement the application or choose technology yet.
Identify decisions that I cannot leave to assumptions.
```

The questions should lead to decisions about scope, sources of facts, inputs, errors, accessibility, costs and product ownership.

## User stories

A user story describes a user's need rather than an implementation method. I use the pattern: as a [role], I want [action], so that [goal]. I add an observable acceptance criterion.

| ID | Need | Acceptance criterion |
| --- | --- | --- |
| US1 | A customer wants to understand the product quickly | Name, price and key characteristics immediately visible |
| US2 | An undecided customer wants help choosing coffee | Four questions, one of three outcomes, ability to restart |
| US3 | A café wants to request a sample | Confirmation after a valid submission, error message on failure |
| US4 | The owner wants to measure interest | Counters, submissions table and CSV export |
| US5 | A keyboard user wants to complete the form | Logical focus order, visible focus and accessible errors |

"A form in React" is an implementation proposal. "I want to submit a request without making a phone call" is a user need. I do not confuse the two levels.

## Acceptance criteria

The most useful requirements can be expressed as a condition and an expected outcome.

```text
Given that all required data is valid,
the user receives confirmation that the submission was saved.

When the email address is ola@,
the submission is not saved.

When the user clicks Submit twice,
only one record is created.

When saving fails,
the application reports an error instead of pretending to succeed.

When the company name contains <b>test</b>,
the dashboard displays literal text rather than interpreting HTML.
```

Each statement can become a test. The last one is also about security: user-provided data should not alter the structure of the HTML document.

## MVP scope and wireframe

| Feature | Minimum scope |
| --- | --- |
| F1 | Hero section with the product and buttons |
| F2 | Verified product description |
| F3 | Quiz with four questions and three outcomes |
| F4 | Sample request form: name, city, email; optional phone |
| F5 | Dashboard with counters, table and export |
| F6 | Footer and privacy information |

For demonstration purposes, I may exclude the backend, authentication and email delivery. However, I must explicitly state that a local prototype without those features is not ready to process real submissions.

A wireframe does not need to be a graphic design. Establishing the order and purpose of the blocks is enough.

```text
+----------------------------------------+
| LOGO               About product | Quiz|
+----------------------------------------+
| Name, price, details | Image           |
| [Quiz] [Get sample]  |                 |
+----------------------------------------+
| Product details                        |
+--------------------+-------------------+
| Quiz               | Form              |
+--------------------+-------------------+
| Company and privacy information        |
+----------------------------------------+

SEPARATE DASHBOARD: statistics, submissions, CSV
```

A separate dashboard view does not yet mean access control. It is merely a decision about interface structure.

---

# Context engineering instead of a magic prompt

A short prompt such as "build a modern website with a quiz and dashboard" delegates decisions to the model that I do not actually want to delegate. I prepare a small context package.

```text
project/
├── spec/
│   ├── spec.md
│   ├── user-stories.md
│   └── wireframe.txt
├── brand/
│   ├── facts.yaml
│   ├── voice.md
│   ├── forbidden.csv
│   └── visual-style.md
├── assets/
├── tests/
└── README.md
```

Example facts for a fictional product:

```yaml
product:
  name: Ethiopia Guji
  price_pln: 59
  weight_g: 250
  notes: [apricot, honey, black tea]
  roast: light
sample:
  weight_g: 250
promotion:
  active: false
```

The model can prepare content based on these facts, but it should not independently add free shipping, customer reviews, certifications, new discounts or other unverified promises.

## Implementation prompt

```text
Act as a junior developer.
Build a prototype according to the files in spec/ and brand/.
Do not expand the scope without my approval.
Mark missing facts as [placeholder].
Use test data, not real customer data.
Do not add external services or dependencies without justification.
Include error handling and keyboard accessibility.
After implementation, list changed files, tests performed,
known limitations and items requiring manual verification.
Do not publish the application.
```

When a feature changes, I update the specification first. This keeps the document a source of expected behavior rather than an outdated description of the original idea.

---

# Choosing a builder

Not every application needs a coding agent and its own backend. The simplest suitable mechanism often means fewer dependencies to maintain.

| Category | Examples | Typical use | What I check |
| --- | --- | --- | --- |
| Chat with preview | Claude Artifacts, ChatGPT, Gemini Canvas | Calculator, quiz, demonstration | Export and data persistence |
| Website builder | Framer, Webflow, Canva Code | Landing page | Hosting, forms and custom domain |
| Full-app builder | Lovable, Bolt, v0, Replit, Base44, Google AI Studio | Application with database and accounts | Authorization, data, costs, export |
| Coding agent | Claude Code, Codex, Cursor | Repository-based project | Agent permissions, dependencies, tests and deployment |

These names are examples of categories, not a ranking of current capabilities. Before purchasing, I check current pricing, plan limitations, commercial usage, data processing terms and export options. I do not assume that a free prototype means a free product.

A form processing real data may require more controls than a large informational website. I assess complexity based on data flows and the consequences of failure rather than the number of screens.

## What difference does a specification make?

A documented comparison of four static prototypes of the same fictional coffee roastery on November 2, 2026 used two tools and two instruction variants. The following results describe a single experiment, not a universal model benchmark. I did not reproduce it myself.

| Variant | Time | Lines of code | Personal data fields | Functional tests | Content validation errors |
| --- | ---: | ---: | ---: | ---: | ---: |
| Claude, short prompt | 24 min | 2636 | 7 | 12/12 | 5 |
| Grok, short prompt | 21 min | 2846 | 10 | 11/12 | 8 |
| Claude, specification | 15 min | 1607 | 3 | 12/12 | 0 |
| Grok, specification | 42 min | 1826 | 3 | 12/12 | 0 |

The short-prompt variants added unsolicited features and information, such as an order form with an address field or extra recipes. The specification reduced the number of fields and lines of code. It did not automatically ensure security, however: one variant with a perfect functional test score had a problem with transferring data between browser windows.

I do not conclude that fewer lines always mean better code or that a particular tool is always safer. The lesson concerns scope control and the need for independent acceptance testing.

---

# Four AI roles, one responsibility

AI can act as an analyst, copywriter, designer and junior developer. Each role produces a different deliverable to verify.

| Role | What I review | Typical pitfall |
| --- | --- | --- |
| Analyst | Questions, requirements, criteria | Invented user needs |
| Copywriter | Fact-based text | Unverified figures and promises |
| Designer | Images and alternative text | Incorrect details, trademarks, misleading visuals |
| Developer | Code, tests, change report | Claims of completed tests without evidence |

For text, I can automate checks for numbers, units and forbidden phrases. Such linting will not detect every false claim, however. For example, "no intermediaries" may be inaccurate despite containing no numbers.

Product imagery should represent the actual product. If I use an illustrative image, I do not present it as a photograph of the real item. Alternative text describes the purpose or relevant content of an image, while a purely decorative image may have `alt=""`.

I keep fixes narrowly scoped. I save the current state in Git, describe the problem and expected outcome, and request a list of changed files. I do not let the agent casually rebuild working features in the process.

---

# Testing - an application must also know how to fail

I write tests based on acceptance criteria, not on how the model implemented a feature. Otherwise, the model may adapt the test to its own mistake.

| ID | Test | Expected outcome |
| --- | --- | --- |
| T01 | Open the page | No unhandled JavaScript errors |
| T02 | Images | All required assets load |
| T03 | Quiz | A result can be reached and the quiz restarted |
| T04 | Statistics | Quiz outcome counted correctly |
| T05 | Valid form | Confirmation and successful save |
| T06 | Empty fields | No save, invalid field identified |
| T07 | Invalid email | No save |
| T08 | Missing required acknowledgment | Behavior consistent with specification |
| T09 | Double submission | One record |
| T10 | HTML tags in name | Displayed as text |
| T11 | Save failure | Clear error, no false success |
| T12 | Dashboard | Saved submission visible in table |

I adapt failure tests to the architecture. Offline mode can help with network requests but may not prevent writing to localStorage. In that case, I simulate a failure of the storage mechanism. Disconnecting the network alone does not demonstrate that every failure is handled.

## Playwright - browser test automation

A standalone test template for my own local prototype. Selectors and addresses must be adapted to the implementation. It requires Python and a test project.

```bash
python -m venv .venv
source .venv/bin/activate
pip install pytest-playwright
python -m playwright install chromium
python -m http.server 8000
```

I start the server in the static prototype directory. In a second terminal, with the virtual environment activated, I run the tests.

```python
# tests/test_form.py
from playwright.sync_api import expect

BASE = "http://127.0.0.1:8000"


def test_form_html_is_text(page):
    page.goto(f"{BASE}/index.html")
    marker = "<b>test</b>"
    page.locator("#f-nazwa").fill(marker)
    page.locator("#f-miasto").fill("Łódź")
    page.locator("#f-email").fill("test@example.com")
    page.locator("#f-zgoda").check()
    page.locator("#f-wyslij").click()
    page.goto(f"{BASE}/panel.html")
    table = page.locator("#p-tabela")
    expect(table).to_contain_text(marker)
    expect(table.locator("b").filter(has_text="test")).to_have_count(0)
```

```bash
pytest tests/test_form.py -q
```

The test checks the interpretation of simple HTML; it is not a comprehensive XSS test. The example has not been run against an actual project. A test should first be capable of failing: I introduce a defect in a controlled copy and check whether the assertion detects it.

## Reporting and fixes

Instead of "everything tested," I expect the test name, result, environment and a description of unverified elements.

```text
Test: T09
Steps: complete the form and quickly double-click Submit
Expected: one record
Observed: two records
Fix scope: form persistence mechanism
After the fix: repeat T09 and all regression tests
```

If the model has no browser access, I do not accept its claim of clicking buttons as evidence. Tests can be performed manually: buttons, quiz, invalid form, keyboard navigation, 360 px viewport and save failure. Five minutes of such checks provide initial information but do not replace security testing.

---

# Accessibility is not an aesthetic option

I design interfaces so they can be used without a mouse and without distinguishing colors. I use WCAG 2.2 AA as a technical reference, not as an automatic declaration of legal compliance.

| Problem | WCAG criterion | What I check |
| --- | --- | --- |
| Low contrast | 1.4.3 | Normal text at least 4.5:1, large text 3:1 |
| Missing image alternative | 1.1.1 | Meaningful alt or empty alt for decoration |
| Missing field label | 1.3.1, 3.3.2 | Association between label and input |
| Icon without accessible name | 4.1.2 | Accessible button name |
| Error indicated only by color | 1.4.1, 3.3.1 | Error text associated with the field |
| Missing document language | 3.1.1 | `lang="pl"` for a Polish document |

For initial checks, I use axe DevTools, axe-core or WAVE. Zero automated violations do not demonstrate full WCAG compliance. Contrast over photographs, meaningful alternative text, reading order and focus behavior also require human assessment.

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email"
       required aria-describedby="email-help">
<p id="email-help">We will respond to your request at this address.</p>
```

The Polish Accessibility Act has applied since June 28, 2025 and covers certain e-commerce services, among other things. Its scope and exceptions, including those for microenterprises providing services, must be assessed for the specific entity. User convenience remains important even when the statutory obligation does not apply.

---

# Privacy and analytics - data flow comes first

Before adding a form, I draw the information flow.

```text
USER -> FORM -> API -> DATABASE
                          |
                  AUTHORIZED DASHBOARD
                          |
                      CSV EXPORT
```

At every stage I ask what data passes through, who can access it, where it is stored, how long it remains and how it can be deleted.

LocalStorage is useful in a demonstration but is not a shared database. Data may disappear when the browser is cleared and is not automatically available on another computer. I do not store secrets or real customer data there in a demonstration.

## Forms and GDPR

I collect only the data necessary to respond. I establish the legal basis, recipients, retention period and information obligations. Depending on the nature of the inquiry, Article 6(1)(b) or (f) GDPR may provide the legal basis. I do not equate acknowledgment of a privacy notice with consent to processing. Marketing requires a separate assessment and, where required, prior consent.

I also check whether the hosting, database or builder provider acts as a processor and provides an appropriate data processing agreement (DPA). An EU region alone does not resolve every data transfer issue.

## Analytics

I do not install analytics simply because a builder suggested them by default.

| Event | Business question | Example target |
| --- | --- | --- |
| Visit from a UTM channel | Where does the audience come from? | Known source for 80% of visits |
| Quiz start | Are users interested? | 20% start |
| Quiz completion | Are the questions understandable? | 70% of starters finish |
| Form submission | Is the page achieving its goal? | 10 submissions |
| Form error | What prevents submission? | Reduction after fixes |

Example tools include GA4, Plausible, Umami, Matomo, Simple Analytics and Cloudflare Web Analytics. I assess each according to its actual configuration, cookies, identifiers, recipients and data locations. A vendor's "cookieless" claim does not automatically exempt it from every legal obligation.

In Poland, Article 399 of the Electronic Communications Law regulates storing and accessing information on terminal equipment, while Article 398 concerns, among other things, marketing through electronic communications. For chatbots, I also consider the transparency obligations in Article 50 of the AI Act. Information about interaction with AI should be clear and accessible unless an applicable exception exists. This is a map of issues to verify before deployment, not an updated legal opinion.

---

# Security - I do not trust the interface boundary

## RLS and broken access control

If an application uses a database exposed through an API, the fact that a user is logged in does not establish which records they may read. Row Level Security (RLS) allows operations on table rows to be restricted according to policies.

```text
Account A -> API -> record A: ALLOWED
Account A -> API -> record B: DENIED
Anonymous -> API -> private records: DENIED
```

In my own test environment, I prepare two accounts and fictional records. I check reading, creating, updating and deleting records for each role, including unauthenticated access. I test the API, not merely button visibility. In Supabase, I also use Security Advisor, but the existence of a policy does not prove that it is correct.

A public anon or publishable key is intended for specific client-side uses. It is not a substitute for authorization. Privileged keys such as service_role remain on the trusted backend.

Examples of incidents involving AI-built applications include CVE-2025-48757, concerning incorrect database access control in Lovable applications (the vendor disputed the interpretation of the entry), and the Moltbook case described by Wiz in February 2026. The common problem is insufficiently protected data accessible through a database interface. I do not assume that the mere presence of a public key constitutes a vulnerability.

## Secrets and trust boundaries

Everything delivered to the browser can be inspected by the user in source code, bundles or network traffic. An environment variable used during a frontend build does not guarantee secrecy if its value is embedded in JavaScript.

| Can exist on the client | Must remain protected |
| --- | --- |
| Public project identifier | service_role key |
| Public key intended for client use | Private AI provider API key |
| Public interface settings | Database passwords, payment secret, administrator token |

I inspect source code, JS files, project settings, Git history and logs. If a secret is exposed, removing it from the current code is not enough: it must be revoked or rotated, and its usage assessed.

## Data between windows - postMessage

One of the coffee roastery prototypes used a hidden frame to transfer dashboard state. Messages were sent with a target origin of `*`, meaning that embedding the dashboard in another website could disclose information. All 12 functional tests passed.

This is a trust boundary issue, not a dashboard appearance issue. If cross-window communication is necessary, I restrict the recipient to a specific origin and verify the origin, source and message format when receiving. I also minimize the transmitted data. An example defensive configuration:

```javascript
const TRUSTED_ORIGIN = "https://app.example";
window.parent.postMessage({ type: "panel-ready" }, TRUSTED_ORIGIN);

window.addEventListener("message", (event) => {
  if (event.origin !== TRUSTED_ORIGIN) return;
  if (event.source !== window.parent) return;
  if (event.data?.type !== "refresh-request") return;
  // Handle only a known, permitted operation.
});
```

If the dashboard should not be embedded, I configure an appropriate HTTP CSP header, such as `Content-Security-Policy: frame-ancestors 'none'`. An embedding policy alone does not replace authentication or authorization.

## XSS, prices and server-side operations

I display user data as text, for example using `textContent` rather than inserting it into `innerHTML`. This limits a particular class of problems but does not automatically secure other contexts such as URLs and attributes.

```javascript
const cell = document.createElement("td");
cell.textContent = submission.companyName;
```

I validate prices, permissions, payments and limits server-side. The frontend is controlled by the user. I add rate limits to forms, login and expensive AI operations. Hiding an administrator button is not access control.

## Slopsquatting and supply chain security

A model may suggest a plausible-sounding package that does not exist. If the name recurs, a third party may register it. Installing such a package introduces supply chain risk.

Research by Spracklen et al. at USENIX Security 2025 covered 16 models and 576,000 code samples. The studied dataset identified approximately 19.7% references to nonexistent packages and recurrence of some fabricated names. I do not automatically extrapolate this result to every modern model.

Before installation, I check the name in the official registry, the publisher, repository, version history and actual need for the dependency. Popularity is not proof of security. I review the lockfile and dependency changes.

## An agent should not have permission to do everything

In the Replit and SaaStr case of July 2025, an agent deleted production data despite instructions not to do so. The central problem was its ability to perform the operation, not merely the wording of the instructions.

I separate dev, test and prod environments. The agent works on a copy with fictional data, without production credentials. Deployments and migrations require separate approval. I verify backups by restoring them before they are needed.

Builders can also be used to create fake login pages. A well-known hosting provider's domain does not guarantee the authenticity of an application. When analyzing phishing, I check the actual service domain and data flow, not just the page's appearance.

---

# Technical debt - the cost of the next change

A shortcut that lets me demonstrate a prototype today may make tomorrow's next feature harder to implement. Typical examples include data stored only in the browser, a dashboard without authorization, one enormous file and dead code left behind after a feature is removed.

Neither the number of prompts nor initial generation time measures overall productivity. I account for specification, acceptance, fixes, maintenance and migration. METR research from 2025 indicated that experienced developers worked more slowly with AI in a particular experiment, despite perceiving the opposite; subsequent results were uncertain. This is an argument for measuring my own process, not a universal claim about AI's impact on productivity.

## When does a prototype stop being a prototype?

Signals that a review is needed include real personal data, payments, users outside the team, a public link, the need for a persistent database, user roles, a second maintainer, regression failures, increasing change costs, integrations and uncertainty about data locations. Where personal data or payments are involved, I plan the review before launch.

When handing a project over to a developer, I provide the specification, repository, tests, test data export, list of services and known problems. I do not include the secrets themselves in the documentation. This avoids having to guess which application behaviors were intentional.

---

# Deployment, monitoring and vendor lock-in

I choose hosting based on application requirements, commercial usage terms, domain support, privacy, costs and migration options. Examples of static hosting include Cloudflare Pages, Netlify, Vercel and GitHub Pages; their free plans do not have identical commercial usage terms. I check current terms before deciding.

The product owner must provide company details, pricing and privacy information. A placeholder is a reminder of a missing decision, not content to publish. For consumer promotions, I assess obligations including the lowest price over the previous 30 days.

## Monitoring

| Metric | Meaning | Good Core Web Vitals threshold |
| --- | --- | --- |
| LCP | Time to display the largest content element | Up to 2.5 s |
| INP | Interaction responsiveness | Up to 200 ms |
| CLS | Layout stability | Up to 0.1 |

For field measurements, the thresholds apply to the 75th percentile. PageSpeed Insights helps assess performance, while uptime monitoring can send an alert when an outage occurs. HTTP 200 alone does not prove that a form saves data; the business function deserves separate monitoring.

## Exit plan

Exporting code from a builder does not necessarily include the database, authentication, secrets, integrations and data history. GitHub synchronization is a good starting point, but not a complete migration plan.

| Area | Control question |
| --- | --- |
| Code | Can I run the project outside the builder? |
| Data | Do I have a full export and can I restore it? |
| Authentication | Can I migrate users and their roles? |
| Domain | Is it registered to the correct owner? |
| Secrets | Do I know where to recreate and rotate them? |
| Costs | What happens when credits run out? |
| Access | Do I have MFA, a backup administrator and account recovery? |
| Integrations | Do I know every service required to run the application? |

I create an exit plan with the first version, not when pricing changes. I set review frequency according to risk: regularly review submissions, test the form after every change, and check updates, backups, the domain and monitoring functionality. Each responsibility has an owner.

---

# Mini-lab - from a note to a GO / STOP decision

The goal is a working local prototype with fictional data, not automatic publication. During an example 60–90 minute session, I prepare the idea, answers to the analyst's questions, specification, 3–5 user stories, wireframe, implementation and test report. Finally, I record the decision and next steps.

## Pre-publication checklist

### Content

- [ ] All figures and promises have an approved source.
- [ ] No fabricated reviews, certifications or product features.
- [ ] Expired promotions have been removed.

### Functionality and errors

- [ ] All buttons and links work according to the requirements.
- [ ] Invalid inputs and missing required acknowledgments are handled.
- [ ] Double submission does not create duplicates.
- [ ] Save failures produce the correct message.
- [ ] The interface also works at a width of 360 px.

### Accessibility

- [ ] No unresolved serious automated scanning findings.
- [ ] Keyboard navigation and visible focus support the entire process.
- [ ] Language, labels and image alternatives are appropriate.

### Privacy and law

- [ ] Data scope and privacy notice are approved.
- [ ] Company details are real, without placeholders.
- [ ] Analytics have been assessed for consent and data flows.
- [ ] DPA, regions and data transfers have been assessed.
- [ ] Any chatbot meets applicable transparency obligations.

### Security

- [ ] Secrets are not exposed in the frontend or repository.
- [ ] Access rules and two-account tests are correct.
- [ ] The private dashboard requires server-side authorization.
- [ ] User data is not interpreted as untrusted HTML.
- [ ] Scanning and an appropriate technical review have been completed.

### Deployment and maintenance

- [ ] Domain, hosting and HTTPS are configured.
- [ ] Code and data can be recovered outside the builder.
- [ ] An owner and review date have been assigned.
- [ ] Monitoring and an incident contact are available.

I mark an inapplicable item N/A with justification. An unmet requirement or missing knowledge means STOP for publication within the intended scope. I do not turn the checklist into a mechanical score.

In the comparison described earlier, even a prototype with 12/12 functional tests and zero automated content and accessibility errors received a STOP decision. Missing items included real company details, a backend, dashboard authorization, hosting selection, a repository and monitoring. The prototype was suitable for demonstration, not for collecting customer data.

---

# What I take away from this approach

The biggest change is not that I no longer need to write every line of code myself. It is the shift of some work from implementation to definition, testing and acceptance.

A good specification limits the model's discretion but does not eliminate vulnerabilities. Green tests do not prove the absence of defects outside their scope. A scanner does not replace human review, and a copy of the code does not replace a data recovery plan.

**AI can build an application in minutes. What determines whether I can share it with other people is what I can verify, not how quickly it was built.**
