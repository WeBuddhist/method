# The WeBuddhist Method

**We feel. AI builds. Repeat.**

**Version:** 2026.12.5  
**Version date:** 20 December 2026

[Download latest PDF](https://github.com/WeBuddhist/method/releases/latest/download/The-WeBuddhist-Method.pdf) · [Versioned releases](https://github.com/WeBuddhist/method/releases) · [Four-step poster](method.png) · [Before-and-after poster](before-after.png)


**Role playbooks:** [🤝 Community Partner](playbooks/community-partner.md) · [🛠️ Solutions Engineer](playbooks/solutions-engineer.md) · [Both shareables](playbooks/README.md)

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
| 🌍 Environment | Community, culture, language, location and the wider environment: demographic and user trends, institutions and alternatives, technological and social changes, regulations and economic conditions. |
| 👥 User personas | Backgrounds, habits, needs and audience share (%). Who uses, decides, influences, organizes or pays? Who do they trust, and where do they get information? |
| 🎯 Primary jobs | What users fundamentally want to accomplish, who wants it, how important it is and how often it arises. |
| ❤️ Urges | Why each job matters: practical, emotional and social motivations; importance, intensity and consequences if the job is not done. |
| 🛤️ Existing solutions & journeys | What users actually do today, including in-person activities, routines, tools, apps and services. What works, what does not, what it costs in time, effort or money, and what makes changing difficult? |
| 😣 Pains | Friction, fears and problems while doing each job. Rank by importance, intensity and frequency. |
| 😊 Joys | Meaningful, enjoyable or satisfying moments while doing each job. Rank by importance, intensity and frequency. |
| 💬 User wishes | What users wish were different and why. Attribute wishes to users; note contradictions between what they say, intend and do. Link concrete requests to the Solution Journal. |
| 🚧 Real constraints | Genuine limits and obligations: language, accessibility, time, cost, connectivity, resources, traditions and other evidence-based constraints. |
| 🔍 Evidence | Distinguish direct observation, user reports, quantitative measurements, team assumptions and AI hypotheses. Record sources and confidence; validate uncertain findings with users. |

### Part 2. Success measures

| Measure | What to evaluate |
|---|---|
| 🎯 Job success | Are users more successful in accomplishing their primary job? |
| 😣 Less pain | Is there less friction, effort or frustration while doing the job? |
| 😊 More joy | Is the experience more meaningful, enjoyable or satisfying while doing the job? |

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

## Further reading

These frameworks informed the research checklist; their solution-side content remains separate from the User Constitution.

- [Strategyzer: Value Proposition Canvas](https://www.strategyzer.com/library/the-value-proposition-canvas)
- [Strategyzer: Business Model Environment](https://www.strategyzer.com/library/your-business-model-environment)
- [Dave Gray: Updated Empathy Map Canvas](https://medium.com/@davegray/updated-empathy-map-canvas-46df22df3c8a)
- [Strategyzer: Business Model Canvas](https://www.strategyzer.com/library/the-business-model-canvas)
- [Strategyzer: Testing Business Ideas](https://www.strategyzer.com/library/testing-business-ideas-book-summary)

## Version history

Versions use `YYYY.MM.REVISION`. Start at revision 1 each month; increment the final number for subsequent releases in that month. Keep the Markdown and PDF aligned.

**Publishing a new version:** Update the Version, Version date and version-history entry here, then commit the matching versioned PDF (`The-WeBuddhist-Method-vYYYY.MM.REVISION.pdf`) and any updated shareables to `main` together. The [Publish WeBuddhist Method workflow](https://github.com/WeBuddhist/method/actions/workflows/publish-method.yml) validates the files, creates the tagged release, publishes the versioned PDF and updates the permanent latest-PDF link automatically. Do not overwrite a published version.

- **2026.12.5** - Strengthen user reality with deeper motivations, prioritization, wider environment, stakeholders and trust, say/do gaps and evidence quality; add section icons.
- **2026.12.4** - Replace Desired Experience with Success Measures; distinguish existing, user-requested and proposed solutions; strengthen first-principles exploration.
- **2026.12.3** - Explicitly exclude even high-level solution concepts; distinguish evidence of existing solutions from proposals; add a learning-feed example.
- **2026.12.2** - Separate user reality and desired experience from the Solution Journal; define the boundary and fresh-start AI workflow.
- **2026.12.1** - First version of the method and User Constitution specification.



