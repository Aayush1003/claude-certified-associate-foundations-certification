# Claude Certified Associate – Foundations

The Claude Certified Associate – Foundations certification validates that an individual can apply Claude to complete business and productivity tasks with minimal guidance. It covers using built-in platform features to streamline workflows, identifying opportunities to improve processes, selecting approaches that balance quality, efficiency, and cost, and recognizing when to escalate technical work to a Claude Developer or Architect.

This page condenses the official exam guide and program pages. The [exam guide](exam-guide.pdf) (version 1.0, effective July 2026) is the authoritative reference, and the maintainer's study notes for this exam are in [notes.md](notes.md), with original practice questions in [practice-questions.md](practice-questions.md) and a timed [mock exam](mock-exam-1.md). The [cheat sheet](cheat-sheet.md) condenses this whole page to one printable page for the day before.

## Exam facts

| Item | Detail |
| --- | --- |
| Exam code | CCAO-F |
| Questions | 60 multiple-choice and multiple-response items |
| Time limit | 120 minutes, with about 135 minutes of total seat time |
| Delivery | Pearson VUE, online proctored or at a test center |
| Passing score | 720 on a scaled range of 100 to 1,000 |
| Fee | 99 USD, before any partner-tier discount shown on the Partner Academy page |
| Validity | 12 months from the date you earn it |
| Prerequisites | None. No course is required |
| Language | English |

Registration requires a partner company email address recognized in the Claude Partner Network. This certification does not count toward Claude Partner Network tier eligibility; the Developer and Architect exams do.

## Audience

The certification is intended for professionals who use Claude as a productivity tool in roles such as operations, marketing, project management, education, communications, and consulting. Candidates sit between casual prompt users and technical practitioners: they translate business objectives into effective Claude interactions, evaluate generated content critically, and know when human review or escalation is required.

For lesson-by-lesson preparation, use the original [course study material](study-material/README.md), organized around the eight prep-course modules.

It is not intended for software developers building against APIs or designing agentic systems. That scope belongs to the Claude Developer and Architect certifications.

## Recommended experience

The exam guide recommends, but does not require:

- Regular, hands-on experience using Claude in a professional setting
- A foundational understanding of structured problem solving, workflow design, and digital tools
- Experience in a role such as business analyst, project manager, operations lead, or consultant
- A practical understanding of AI limitations, including hallucinations, context constraints, and data sensitivity

## Skills measured

| # | Domain | Weight |
| :---: | --- | :---: |
| 1 | Prompting and Task Execution | 14% |
| 2 | Output Evaluation and Validation | 21% |
| 3 | Product and Model Selection | 12% |
| 4 | Workflow Integration and Solution Design | 16% |
| 5 | Configuration and Knowledge Management | 12% |
| 6 | Governance, Risk, and Responsible Use | 15% |
| 7 | Troubleshooting and Optimization | 10% |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#d97757", "pie2": "#c9a227", "pie3": "#7d8c5c", "pie4": "#7a93ab", "pie5": "#a17ba5", "pie6": "#5f9c93", "pie7": "#c8b08a", "pie8": "#cfa18c", "pieOpacity": "1"}}}%%
pie showData
    "Output Evaluation and Validation" : 21
    "Workflow Integration and Solution Design" : 16
    "Governance, Risk, and Responsible Use" : 15
    "Prompting and Task Execution" : 14
    "Product and Model Selection" : 12
    "Configuration and Knowledge Management" : 12
    "Troubleshooting and Optimization" : 10
```

Summary of what each domain tests. The full objective lists are in section 6 of the exam guide.

1. **Prompting and Task Execution.** Writing effective prompts, decomposing complex requests, iterating to improve output, and adapting strategy to the task type.
2. **Output Evaluation and Validation.** Checking outputs for accuracy and completeness, identifying hallucinations and bias, applying fact-checking, deciding when human review is needed, and adapting outputs for the intended audience. This is the heaviest domain.
3. **Product and Model Selection.** Choosing among product features such as Projects, research mode, and Artifacts; differentiating Haiku, Sonnet, and Opus; aligning model choice with cost, speed, and quality; managing context limitations.
4. **Workflow Integration and Solution Design.** Analyzing requirements, using Claude for research and planning, integrating it into existing workflows, and communicating its value and limits to stakeholders.
5. **Configuration and Knowledge Management.** Configuring Projects with instructions and knowledge sources, managing connectors such as Google Drive and Gmail, and maintaining system-level instructions.
6. **Governance, Risk, and Responsible Use.** Identifying appropriate use cases, applying data sensitivity and privacy considerations, and following organizational AI policy.
7. **Troubleshooting and Optimization.** Diagnosing underperforming prompts, adjusting based on feedback, and optimizing workflows.

## Official documents

| Document | Local copy | Source |
| --- | --- | --- |
| Exam guide | [PDF](exam-guide.pdf) | [Partner Academy certifications page](https://anthropic-partners.skilljar.com/page/partner-certifications) |
| Exam policy | Official policy on the Partner Academy page | [Partner Academy certifications page](https://anthropic-partners.skilljar.com/page/partner-certifications) |
| Terms and conditions | Official terms on the Partner Academy page | [Partner Academy certifications page](https://anthropic-partners.skilljar.com/page/partner-certifications) |

Registration: [Claude Certified Associate – Foundations Certification](https://anthropic-partners.skilljar.com/claude-certified-associate-foundations-certification). Prep courses: [Associate – Foundations prep path](https://anthropic-partners.skilljar.com/path/claude-certified-associate-foundations) (8 courses).

## Preparing

Everything above restates official material. The advice below is this repository's recommendation.

Suggested order of work:

1. Read the exam guide in full, then self-assess against each objective in section 6. The guide states it is the authoritative scope; anything not in the blueprint is not on the exam.
2. Complete the [Associate prep courses](https://anthropic-partners.skilljar.com/path/claude-certified-associate-foundations) on Partner Academy.
3. Build something real: configure a Project with instructions and knowledge sources, run a workflow through it, and review the outputs for accuracy and bias. The exam rewards applied judgment over recall.
4. Review the Anthropic documentation for Projects, Artifacts, Memory, and Skills.
5. Work the three sample questions in section 8 of the exam guide and read the rationale for each answer, including why the wrong options are wrong.

## 7-day readiness plan

Use this short plan after you have covered the material once:

| Day | Work |
| --- | --- |
| 1 | Review the blueprint and recall the seven domain weights from memory. |
| 2 | Drill output evaluation: verify claims, find omissions, and decide when human review is required. |
| 3 | Practice prompting and model selection with realistic tasks of different cost, urgency, and complexity. |
| 4 | Build or walk through a recurring workflow, including Project instructions, maintained knowledge, and escalation points. |
| 5 | Review governance scenarios for privacy, fairness, accountability, policy, and consequential decisions. |
| 6 | Take mock exam 1, review every miss by domain, then revise the weakest two domains. |
| 7 | Take mock exams 2 and 3 under timed, closed-book conditions; stop studying if you are consistently comfortable with the rationales. |

## Final readiness checklist

- I can explain the 21%, 16%, 15%, and 14% domain priorities and identify the smaller domains.
- I can distinguish shared Project instructions and knowledge from one-off prompt details.
- I can choose the smallest sufficient model after identifying cost, speed, quality, and context constraints.
- I can verify specific and consequential claims against a source of record.
- I can identify omissions, bias, stale knowledge, and unsupported recommendations.
- I can place human review at consequential or regulated boundaries.
- I can minimize sensitive data and recognize that a prompt is not a technical control.
- I can diagnose a change before rewriting a prompt or switching models.
- I can define a bounded first step for a new Claude-supported workflow.
- I have taken all three mocks once without notes and can explain why each missed answer was wrong.

Points that commonly surprise candidates, all drawn from the official documents:

- Output Evaluation and Validation is the largest domain at 21%. Prompting is only 14%.
- Sample rationales reward verifying claims against authoritative sources rather than trusting model confidence, matching the model tier to the task rather than defaulting to the largest model, and anonymizing regulated data before upload rather than relying on instructions to the model.
- The exam is closed book. Notes, documentation, and browser translation tools are not permitted.
- There is no practice exam. The sample questions in the guide are the only official items available.

## Related certifications

- The Claude Developer and Architect certifications are for technical API, MCP, code, and solution-architecture work beyond this Foundations exam.

---

Repository review updated 2026-12-25. Use the local [exam guide](exam-guide.pdf) and current Partner Academy pages as the authoritative sources. [Repository index](README.md)
