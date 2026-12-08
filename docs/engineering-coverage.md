# Software engineering coverage

Use this map to choose packs for an engineering task or to find gaps in the catalog.
The areas come from the IEEE Computer Society and SFIA's software engineering competency
mapping. They cover technical work, project coordination, and professional practice.
The same engineer may be responsible for several areas, depending on the project and
the team. [SWEBOK and SFIA competency map](https://sfia-online.org/en/tools-and-resources/bodies-of-knowledge/software-engineering-body-of-knowledge/swebok-software-engineering-body-of-knowledge/swebok4-sfia9-the-guide-to-the-software-engineering-body-of-knowledge), [IEEE Software Engineering Competency Model](https://ieeecs-media.computer.org/media/education/swebok/swecom.pdf)

| Engineering work | Packs | What the rules cover |
| --- | --- | --- |
| Requirements and discovery | `planning`, `teamwork` | User problem, requirements ambiguity, measurable acceptance criteria, affected stakeholders |
| Architecture, design, and models | `architecture`, `design-review` | Domain boundaries, interfaces, system flows, design alternatives, compatibility, decision records |
| Construction and integration | `naming`, `tidy`, `comments`, `errors`, `database`, `jobs`, language packs | Implementation conventions, documented interfaces, failure handling, persistence, asynchronous work |
| Testing and software quality | `testing`, `reviews`, `accessibility` | Behavior checks, boundary testing, code review evidence, keyboard and assistive technology |
| Configuration management and software delivery | `delivery`, `comments`, `conduct` | Clean builds, CI checks, artifact promotion, rollout criteria, recovery, change records |
| Operations and support | `reliability`, `investigation`, `issue-management` | Service health, alerts, incident roles, diagnostics, recovery, issue intake |
| Maintenance and evolution | `maintenance`, `architecture`, `database`, `delivery` | Refactoring, dependency upgrades, deprecation, live migrations, mixed-version releases, retirement |
| Engineering management and process | `planning`, `issue-management`, `teamwork` | Scope, estimates, sequencing, backlog, coordinating decisions, handoffs, retrospectives |
| Professional practice and security | `teamwork`, `conduct`, `security` | Mentoring, constructive dissent, authorization, trust boundaries, data protection |
| Economics and measurement | `planning`, `design-review`, `maintenance`, `investigation` | Delivery budget, operating cost and capacity assumptions, dependency cost, benchmarks |

Computing, mathematical, and engineering foundations inform these practices. The catalog
gives them practical application through modeling, concurrency, data, and measurement.
Specialist areas such as formal verification, safety engineering, internationalization,
and native accessibility still need dedicated guidance. This catalog addresses engineering
team practices such as mentoring and delivery coordination. Hiring, performance
evaluation, and staffing require organization-specific processes.

## Sources behind the rules

Community threads give examples of failures and trade-offs in practice. They are
individual accounts. Engineering guides and standards provide a second reference
where the practice generalizes.

- **Planning and design.** Practitioners describe short problem statements helping with late design disagreements and mandatory long design documents turning into rubber stamps. Use a short plan for clear, reversible work. For consequential designs, compare options, involve the affected owners, and preserve the decision rationale in the project's existing record. [Reddit on design docs](https://www.reddit.com/r/ExperiencedDevs/comments/1ezocrn/technical_design_documents_how_much_value_do_they/), [Reddit on redesign during PR review](https://www.reddit.com/r/ExperiencedDevs/comments/1rfz8wy/pr_review_keeps_turning_into_redesign_debate/), [Rust RFC process](https://rust-lang.github.io/rfcs/)
- **Issue management.** Intake and ready work benefit from separate states. Capture evidence before ranking work, preserve useful details when merging duplicates, and give blocked work an explicit next action. Use the project's own tracker and severity conventions. [Reddit on backlog setup](https://www.reddit.com/r/ExperiencedDevs/comments/1fjmj0v/what_backlog_setup_do_you_use/), [Kubernetes issue triage](https://www.kubernetes.dev/docs/guide/issue-triage/)
- **Teamwork.** Experienced engineers describe breaking down ambiguity, making trade-offs legible, involving other roles early, and giving mentees decision space with guardrails. Choose live or asynchronous coordination to fit the people and the decision. [Reddit on senior engineering skills](https://www.reddit.com/r/ExperiencedDevs/comments/1rpo0gt/senior_engineers_what_noncoding_skill_made_the/), [Reddit on mentorship](https://www.reddit.com/r/ExperiencedDevs/comments/1s29jjc/what_is_your_mentorship_style/), [Reddit on working with product and design](https://www.reddit.com/r/ExperiencedDevs/comments/1jmblgq/how_does_your_team_collaborate_with_pms_and_uiux/)
- **Review and testing.** Keep related behavior and proof together in a review. Verify that a passing check exercises the changed path. When a confirmed flaky test leaves a gate, preserve evidence and make the repair visible. [Hacker News on review size and context](https://news.ycombinator.com/item?id=40851895), [Google's code review guide](https://google.github.io/eng-practices/review/reviewer/looking-for.html), [Reddit on failing builds](https://www.reddit.com/r/ExperiencedDevs/comments/1eu55fh/is_it_okay_for_builds_to_fail_and_still_merge_them/), [Google on flaky tests](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- **Delivery and reliability.** Deployment accounts describe promoting a verified artifact, watching affected behavior under partial traffic, and testing compatibility with newly written data. Rollout thresholds and recovery procedures depend on the service. Incident guidance supplies role ownership, user-impact signals, and corrective follow-up. [Reddit on deployment practices](https://www.reddit.com/r/ExperiencedDevs/comments/1b61x2o/what_does_your_deployment_process_look_like/), [Google SRE on canaries](https://sre.google/workbook/canarying-releases/), [AWS on rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/), [Google SRE incident management](https://sre.google/resources/practices-and-processes/incident-management-guide/)
- **Maintenance and investigation.** Tie debt repayment to an observed cost or risk. Diagnose failures by comparing working and failing conditions before changing a candidate cause. The investigation pack follows the existing rules from the Hunkyard source library. [Reddit on refactoring strategies](https://www.reddit.com/r/ExperiencedDevs/comments/13pdrfn/how_do_you_account_for_refactoring_and_dealing/), [Superpowers systematic debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging)
- **Accessibility.** Practitioners report that automated scans miss focus restoration and some screen-reader announcements. Verify the affected interaction with the keyboard and the relevant assistive technology. [Reddit on what scanners miss](https://www.reddit.com/r/accessibility/comments/1wjjp81/what_accessibility_issues_do_automated_scanners/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [W3C accessibility evaluation](https://www.w3.org/WAI/test-evaluate/)

## What to borrow from agent skills

| Skill or workflow | What users report | Pack practice |
| --- | --- | --- |
| Superpowers brainstorming and review | Some users reported that explicit design and verification surfaced missing decisions. Others reported excessive questioning and duplicated plan work for small tasks. [Positive Reddit report](https://www.reddit.com/r/ClaudeCode/comments/1r9y2ka/claude_codes_superpowers_plugin_actually_delivers/), [Critical Reddit report](https://www.reddit.com/r/ClaudeCode/comments/1rmi6pr/anyone_else_not_a_fan_of_the_superpowers_plugin/) | Scale planning to ambiguity and reversibility. Review consequential decisions early. |
| Matt Pocock's grilling and Wayfinder | Users reported that structured questions helped on ambiguous work, with substantial time cost for some small tasks and large repositories. [Reddit experience thread](https://www.reddit.com/r/ClaudeCode/comments/1w89udt/matt_pocock_skills_grilling_and_wayfinder_how_is/), [Reddit workflow by task size](https://www.reddit.com/r/ClaudeCode/comments/1wmax2u/whats_your_actual_claude_code_workflow_by_task/) | Resolve questions that change the outcome. Reuse the issue tracker and existing decision record. |
| Agent-assisted code review | A practitioner reported that review without the original specification missed discrepancies. Other participants noted the token cost of running a full workflow for each change. [Hacker News discussion](https://news.ycombinator.com/item?id=48015397) | Review against the requested behavior and actual verification evidence. Load the relevant topics for the work at hand. |
