# The WeBuddhist Method

**We feel. AI builds. Repeat.**

**Version:** 2026.12.4  
**Version date:** 20 December 2026

[Download the PDF (v2026.12.4)](The-WeBuddhist-Method-v2026.12.4.pdf) · [Four-step poster](method.png) · [Before-and-after poster](before-after.png)

<p>
  <a href="method.png"><img src="method.png" alt="The WeBuddhist Method: four-step workflow" width="340" /></a>
  <a href="before-after.png"><img src="before-after.png" alt="Before and after: human relay versus shared experiences and feelings" width="340" /></a>
</p>

*The original four-step poster uses the term “Product Constitution.” The current name is User Constitution, as defined below.*

Every product or service must have its own **User Constitution**. It is the living foundation for all decisions: a description of users, their reality and how we measure improvements in their lives. It does not prescribe a product or technology. Both humans and AI agents must use it.

## The four-step method

1. **Feel together.** Share real users’ experiences, in person or online. Feel their urge to get the main job done, their pain while doing it and their joy while doing it. Validate your understanding directly with them.
2. **Document what they feel.** Speak in your own language. Let AI organize what you observe, feel and measure into the User Constitution. Include evidence, distinguish facts from assumptions and keep the document current.
3. **Build with AI.** Guide AI with the User Constitution and analytics. Find solutions, fix bugs, build or improve features, automate tests and analytics. Review, test and deploy. Record solutions separately in the Solution Journal.
4. **Feel again with more users.** Use the new solution together. Measure: is the main job easier to complete, with less pain and more joy? Feed firsthand observations and analytics back into the User Constitution.

**Repeat with users.** Update the Constitution whenever new evidence changes what we know.

## Working rules for humans and AI

- **Humans:** Work directly with users. If a request is unclear, ask which primary job it serves. Each community pair (Community Partner + Solutions Engineer) owns its analytics and validates outcomes with users.
- **AI agents:** Read the Constitution and analytics. If evidence is missing, ask or label assumptions. Explore alternatives, implement, test and build measurement into the solution.

## User Constitution

Required for every product or service. The Constitution describes the people we serve, what they fundamentally want to accomplish, and how to measure whether their lives improve. Do not prescribe their ideal experience or assume users can imagine every possible improvement. It should remain useful even if our current product, codebase and technology disappear.

| | Ideal | Maximum |
|---|---:|---:|
| User personas | 1-3 | 5 |
| Primary jobs | 1-3 | 5 |

Start with as few as possible. Limits apply across the entire product or service. Estimate or measure each persona’s share of the audience; when groups are exhaustive and non-overlapping, shares must total 100%. Label estimates.

### Part 1. User reality

| Part | What to document |
|---|---|
| Context | Community, culture, language, location, environment, trends and existing ecosystem. |
| User personas | Backgrounds, habits, motivations, needs and audience share (%). |
| Primary jobs & urges | What users fundamentally want to accomplish, who wants it, why it matters and how often. |
| Existing solutions & journeys | How users accomplish each job today: routines, in-person activities, tools, apps and services. Document what works and what does not, without assuming a new solution will be better. |
| Pains & joys | What causes friction or makes the experience enjoyable while doing each job. |
| User wishes | What users wish were different, and why. Record these as attributed research evidence, not requirements; put concrete solution requests in the Solution Journal, linked to the underlying wish. |
| Real constraints | Evidence-based limits: language, accessibility, connectivity, resources, traditions and other genuine obligations. |
| Evidence | Firsthand experience, interviews, observations, feedback, qualitative analysis and quantitative analytics. |

### Part 2. Success measures

| Measure | What to evaluate |
|---|---|
| Job success | Are users more successful in accomplishing their primary job? |
| Less pain | Is there less friction, effort or frustration while doing the job? |
| More joy | Is the experience more meaningful, enjoyable or satisfying while doing the job? |

Use qualitative and quantitative evidence, baselines and outcome targets where known; label provisional estimates and targets. Measure user benefit, not feature delivery or usage of a particular mechanism. Keep the measures and assumptions open to revision when new evidence reveals unexpected benefits or unmet needs.

> **The golden rule:** Be specific about the job. Be open about the solution.

## Where we draw the line

The Constitution describes the **what and why**, not a prescribed ideal experience or a mechanism for achieving it. Even high-level proposed solution concepts belong in the Solution Journal. Users' requests are evidence of what they believe would help, not necessarily the best solution. AI must be free to discover a completely different solution, even if it is not an app.

| User Constitution: user jobs and outcomes | Solution Journal: proposed mechanisms |
|---|---|
| Help users discover new teachings daily, in short breaks. | An Instagram-style feed with short videos and image carousels. |
| Help users remember their daily practice. | Send push notifications. |
| Help users feel progress and continuity. | Implement a streak counter. |
| Help remote participants feel part of a group chanting event. | Build an iOS app or a VR experience. |
| Help students find relevant commentaries. | Use semantic search or a vector database. |
| Make teachings accessible to people without reliable internet. | Use Flutter or a local SQLite database. |

**Boundary test:** Would this statement still matter if we replaced the entire product with a completely different solution? If it names a mechanism, feature, platform or technology, rewrite it as a user outcome. Keep genuine external constraints, with evidence. **Existing solutions:** Document tools and approaches as evidence of what users do, prefer, struggle with or enjoy, never as recommendations for what to build. Include only observed or evidenced preferences; label assumptions. Record users' underlying wishes and motivations as research, and preserve their concrete feature requests in the Solution Journal with their original context. Distinguish user-reported wishes from observed behaviour.

## Keep a separate Solution Journal

Record all proposed solutions here, whether suggested by users, our team or AI. Include high-level concepts, inspirational examples, interaction patterns, features, prototypes, experiments and their results, designs, architecture and technical decisions. Label the source of each idea and link user requests to the original evidence. Link each hypothesis to a primary job, pain or joy. Treat ideas as optional and challengeable, never as Constitution requirements.

## Give new AI models a fresh start

- **Improve today:** Give AI the Constitution, analytics, current product and Solution Journal. Reuse what works and improve it.
- **Rethink from scratch:** Give the latest AI model the Constitution and solution-independent evidence. Withhold explicit feature requests, proposed solutions, our product and stack; retain the underlying user wishes, primary jobs, observed behaviour, pains, joys and real constraints. Omit names of existing tools when not essential to the evidence. Ask AI to challenge assumptions, explore different approaches and identify potentially unrecognized needs, clearly labelled for validation.
- **Compare and test:** Ask AI to explore current technologies and non-software alternatives against the same user outcomes and real constraints. Then introduce the Solution Journal, including user-requested solutions, and compare the ideas. Validate the strongest ideas and any newly identified needs with real users.

> **We are committed to serving users, not preserving products.**
>
> The Constitution is the enduring foundation. Every solution is replaceable.

## Version history

Versions use `YYYY.MM.REVISION`. Start at revision 1 each month; increment the final number for subsequent releases in that month. Keep the Markdown and PDF aligned.

- **2026.12.4** - Replace Desired Experience with Success Measures; distinguish existing, user-requested and proposed solutions; strengthen first-principles exploration.
- **2026.12.3** - Explicitly exclude even high-level solution concepts; distinguish evidence of existing solutions from proposals; add a learning-feed example.
- **2026.12.2** - Separate user reality and desired experience from the Solution Journal; define the boundary and fresh-start AI workflow.
- **2026.12.1** - First version of the method and User Constitution specification.


