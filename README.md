# The WeBuddhist Method

**We feel. AI builds. Repeat.**

**Version:** 2026.12.3  
**Version date:** 20 December 2026

[Download the PDF (v2026.12.3)](The-WeBuddhist-Method-v2026.12.3.pdf) · [Four-step poster](method.png) · [Before-and-after poster](before-after.png)

<p>
  <a href="method.png"><img src="method.png" alt="The WeBuddhist Method: four-step workflow" width="340" /></a>
  <a href="before-after.png"><img src="before-after.png" alt="Before and after: human relay versus shared experiences and feelings" width="340" /></a>
</p>

*The original four-step poster uses the term “Product Constitution.” The current name is User Constitution, as defined below.*

Every product or service must have its own **User Constitution**. It is the living foundation for all decisions: a description of users, their reality and the experience we want to improve. It does not prescribe a product or technology. Both humans and AI agents must use it.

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

Required for every product or service. The Constitution describes the people we serve and the change we want to make in their lives. It should remain useful even if our current product, codebase and technology disappear.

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
| User journeys | How users accomplish each job today: routines, tools and current alternatives, documented as observations. |
| Pains & joys | What causes friction or makes the experience enjoyable while doing each job. |
| Real constraints | Evidence-based limits: language, accessibility, connectivity, resources, traditions and other genuine obligations. |
| Evidence | Firsthand experience, interviews, observations, feedback, qualitative analysis and quantitative analytics. |

### Part 2. Desired experience

| Part | What to document |
|---|---|
| Desired outcomes | Describe what should become easier, less painful or more joyful for each primary job, without specifying how. |
| Success measures | Define how to measure the outcomes, including baselines and targets where known. Measure user benefit, not feature delivery. |

> **The golden rule:** Be specific about the experience. Be open about the solution.

## Where we draw the line

The Constitution defines the **what and why**, never the mechanism or the **how**. Even high-level solution concepts and inspirational examples belong outside the Constitution. AI must be free to discover a completely different solution, even if it is not an app.

| In the Constitution | Outside the Constitution |
|---|---|
| Help users discover new teachings daily, in short breaks. | An Instagram-style feed with short videos and image carousels. |
| Help users remember their daily practice. | Send push notifications. |
| Help users feel progress and continuity. | Implement a streak counter. |
| Help remote participants feel part of a group chanting event. | Build an iOS app or a VR experience. |
| Help students find relevant commentaries. | Use semantic search or a vector database. |
| Make teachings accessible to people without reliable internet. | Use Flutter or a local SQLite database. |

**Boundary test:** Would this statement still matter if we replaced the entire product with a completely different solution? If it names a mechanism, feature, platform or technology, rewrite it as a user outcome. Keep genuine external constraints, with evidence. **Existing solutions:** Document tools and approaches as evidence of what users do, prefer, struggle with or enjoy, never as recommendations for what to build. Include only observed or evidenced preferences; label assumptions.

## Keep a separate Solution Journal

Record all proposed solutions here, including high-level concepts, inspirational examples, interaction patterns, features, prototypes, measured experiments, designs, architecture and technical decisions. Link each hypothesis to a primary job, pain or joy. Treat ideas as optional and challengeable, never as Constitution requirements.

## Give new AI models a fresh start

- **Improve today:** Give AI the Constitution, analytics, current product and Solution Journal. Reuse what works and improve it.
- **Rethink from scratch:** Give the latest AI model only the Constitution and solution-independent evidence. Do not reveal the current product, stack or solution proposals initially.
- **Compare and test:** Ask AI to explore current technologies and non-software alternatives against the same user outcomes and real constraints. Then review the Solution Journal and validate the strongest ideas with users.

> **We are committed to serving users, not preserving products.**
>
> The Constitution is the enduring foundation. Every solution is replaceable.

## Version history

Versions use `YYYY.MM.REVISION`. Start at revision 1 each month; increment the final number for subsequent releases in that month. Keep the Markdown and PDF aligned.

- **2026.12.3** - Explicitly exclude even high-level solution concepts; distinguish evidence of existing solutions from proposals; add a learning-feed example.
- **2026.12.2** - Separate user reality and desired experience from the Solution Journal; define the boundary and fresh-start AI workflow.
- **2026.12.1** - First version of the method and User Constitution specification.

