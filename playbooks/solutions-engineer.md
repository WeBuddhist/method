# Solutions Engineer playbook

**Feel together. Guide AI. Build and measure.**

[← All playbooks](README.md) · [WeBuddhist Method](../README.md) · [Shareable image](solutions-engineer.png)

<img src="solutions-engineer.png" width="360" alt="Solutions Engineer four-step guide">

## Your role

You own documentation and delivery from the first meeting through every release and follow-up. You and the Community Partner share responsibility for user outcomes and analytics. Join users directly, exercise technical judgment and guide AI. The Community Partner represents the community, helps you reach people and contributes evidence and feedback.

**Every change starts with an end user.** Before building, trace the proposal to one person’s job and all three feelings. What drives them? Where do they struggle? Which small moments do they enjoy? Join them to find out. A feature request can start the conversation.

### 1. 🤝 Feel together

- Join the Community Partner and users in their actual Buddhist activities, in person or online. Use what they use, observe the real environment and talk to both leaders and members.
- Feel the urge to accomplish the **primary job**, and the pains and joys while doing it. Ask why the job matters. Confirm your understanding directly with users.
- When asked for a feature, stop and ask: who needs this, what primary job is it for, and where does it fit in the User Constitution? Push back respectfully if context is missing.
- Aim to spend 80% of working time with the people you serve. Help the Community Partner get access to the group channel, Calendar or Meet invitations, the relevant Drive workspace and test builds.
- Make sure each encounter leaves concrete **User Evidence** in Drive. If capture fails, fix the process. For example, set up an easy voice-note upload or use an approved tool to turn a consented recording into draft notes. Check AI summaries against their sources.

### 2. 🎙️ Document what they feel

- Capture voice notes in your own language, observations, screenshots (with consent), and measurements. Let AI organize them into the **User Constitution** and keep it current.
- Review the evidence with your Community Partner. Separate observation, user reports, measurements, team assumptions and AI hypotheses. Focus on 1–3 personas and primary jobs where possible, maximum 5 of each.
- Document existing solutions, actual constraints and baseline measures. Preserve user-requested features and our ideas separately in the **Solution Journal**; no implementation or proposed feature belongs in the Constitution.
- Maintain the **User Evidence** and **Solution Journal** folders and the **User Constitution** and **Product Specifications** documents in the relevant Drive workspace. Link existing files and issues. Keep sensitive material in its authorized location.

- Give AI the Constitution and relevant analytics. Ask it to challenge assumptions and explore alternatives, including non-software solutions. For a fresh-start exploration, withhold proposed mechanisms and technical stack until after the first pass.
- Compare options with users and the Community Partner. Try prototypes or live edits together. Keep alternatives and reasons in the Journal. In Product Specifications, link each agreed change to the job, urge, pains and small joys in the Constitution. State what should improve, what must stay enjoyable and how users will check it. Link designs, issues and bug reports.

### 3. ✨ Build with AI

- Build from the agreed Product Specifications. Use the Constitution to check the job and the outcome.
- Reuse existing capabilities in the mother app, Studio, library, backend or Academy before creating anything new. Customize, improve and add features; do not duplicate an existing capability from scratch.
- Build a working web solution first where appropriate, then deliver mobile or other platforms as needed. Fix bugs, improve existing features and build new ones, including all necessary data, texts, translations, audio, videos, chatbots and backend services.
- Let AI automate tests, analytics, feedback collection and classification. Define event/metrics and success measures before deployment, including job success, less pain and more joy. The pair—not a dedicated analytics team—owns analysis.
- Review AI's work for usability, correctness, privacy, security, accessibility, maintainability and religious/cultural accuracy with the Community Partner. Use automated tests, safe staged rollout and rollback when changes could disrupt users; then deploy promptly.
- Record experiments and implementation decisions in the Solution Journal. Community-specific frontends, features and local data/backends can move quickly when necessary, using safe access and a clear migration path; do not compromise shared infrastructure or create duplicate data unnecessarily.
- Deliver a tested, versioned nightly build to the Community Partner and intended users, directly or through the partner. Include a working link or installation steps, what changed and one task to try. Check users can open it. A successful deployment alone does not complete this step.
- Start with daily cycles. Deliver a new build every day during events and other intensive periods. In quieter periods, agree on a pace that fits the community, such as every two days.

**AI brief.** “Show the evidence for the end user’s job, urge, pains and small joys. Flag gaps for us to check with users. Compare ways to ease the pain, protect existing joys and add a small new joy. Label new ideas as hypotheses. Build the agreed option from Product Specifications and help us test the impact with users.”

### 4. 👥 Feel again with more users

- Use the working solution together with the Community Partner and more real users, not only team members. Check how it actually feels during the primary job.
- Compare evidence before and after: completion, time/effort, errors or friction, user descriptions of joy and meaningful progress. Review automated quantitative analytics and AI-organized qualitative feedback daily when useful.
- During live events, monitor critical experience signals and fix urgent problems promptly; verify with users on the same day when feasible. Don't wait until the event ends.
- Link fresh evidence to the build users tested. Record the outcome and next decision in the Journal. Revise the Constitution when warranted and the Specifications when the team agrees on a change. Confirm the next session with the Community Partner.

**Plan transitions around the user.** In Product Specifications, show the current journey, the familiar parts to keep (at least 80%), the changes allowed this phase (at most 20%) and the later phases. Estimate what people must relearn, weighted by frequency and effort. A 90% redesign needs at least five phases. Count changes across builds within a phase. Advance only when returning users can do their work comfortably. If they struggle, simplify or restore familiar cues first.

## What to do in real situations

| Situation | What to do |
| --- | --- |
| A leader or manager hands you a task | Ask who it is for, which primary job it serves, and why. Find the evidence in the Constitution or gather it with users before building. |
| AI proposes a feature already in the mother product | Reuse or extend the shared implementation. Avoid duplicate code and data. |
| A community needs a feature or dataset urgently | Build the smallest safe community-specific change. Document the need, ownership and migration path; bring mature shared improvements to the sprint review. |
| Analytics shows a drop or a live issue | Check the signal against users' firsthand experience, investigate with AI, fix and measure again. |
| A user asks for a familiar app-style solution | Capture the wish and context in the Constitution; preserve the concrete feature idea in the Solution Journal. Ask AI for alternatives from first principles. |
| AI-generated code or content is doubtful | Test and review; ask the Community Partner or relevant Buddhist domain specialist for validation. Do not ship a harmful or unreliable change. |
| You cannot explain the primary job or measure improvement | Pause implementation and return to users. Clarify the outcome and baseline first. |

## Rhythm and evidence

- **Every workday:** work with users, maintain the four artifacts, guide AI and review feedback and analytics. Release at the agreed pace. Time-sensitive issues take priority.
- **Each sprint:** show what was learned and what improved; compare community constitutions, solutions and data. Submit reusable, validated improvements to the mother app/Studio/Academy, shared backend/library and mother constitution where appropriate. Review shared changes for long-term quality and consistency.
- **First month:** establish a grounded Constitution and baseline; release a working community solution; measure at least one completed loop with users and report results against agreed success measures. Use concrete evidence, not a list of completed coding tasks.

**You succeed when users get their main job done more easily, with less pain and more joy.**
