# SidelineReel | Product Manager Assessment
**Smriti Aggarwal | Ajaia LLC**

**Video walkthrough:** [Insert video link]  
**Interactive prototype:** https://claude.ai/artifact/VN6uHWAfM4LB4yNgHeMWJR  
**Resume:** [Insert public resume link]  
**Company:** https://ajaia.ai

---

# My Approach

The first thing I considered was what parents and coaches are actually relying on SidelineReel to do. It is not just identifying interesting moments in a game; it is making sure every child receives the highlights that belong to them.

That distinction shaped my approach to the assessment.

I found three areas worth addressing: the reliability of player identification, the gap between generating a reel and getting parents to engage with it, and the accuracy of the metrics being used to measure that engagement.

I would start by strengthening the core experience before expanding into larger features. A product can generate more content, but if users cannot trust that content, adding more functionality will not solve the underlying problem.

# TASK 1 — Roadmap and Prioritisation

## 1. What the evidence tells me

| Evidence | My interpretation |
|---|---|
| 3 of 5 support tickets concern incorrect player identification | This appears to be a recurring problem across clubs and sports, not just an isolated incident. |
| Approximately 30% of generated reels are never opened | Generating a reel is not the same as successfully engaging a parent. |
| 92% Reel Share Rate, calculated only among opened reels | The metric presents a more positive picture than overall engagement may justify. |
| 90% of weekly auto-recaps have Share button usage | The recap-sharing experience already demonstrates strong engagement and should be protected. |
| 58% of surveyed parents want more editing controls | There is clear stated interest, but actual product usage needs to be considered too. |
| Only 6% of parents opened Reel Editor, with fewer than 1% of those completing an edit | Expanding the editor without understanding the friction could lead to low adoption. |
| Ridgeline is worth $180,000 per season and is a renewal risk | Livestreaming deserves urgent commercial attention, even if it is not immediately a build commitment. |
| Requests for a sports-neutral icon and missing watermark | Both deserve attention, but neither appears to be a major strategic priority. |

One distinction I would make is that three support tickets do not tell us the actual player-identification error rate. They tell us the problem exists across multiple clubs. I would validate its frequency through a manual audit of historical footage before setting a baseline.

## 2. Recommended priorities

| Priority | Initiative | Decision |
|---|---|---|
| 1 | Roster tagging accuracy and coach verification | Build first |
| 2 | Notification timing and delivery | Investigate and improve |
| 3 | Share-rate measurement | Correct immediately |
| 4 | Auto-recap experience | Maintain and optimise |
| 5 | Reel Editor improvements | Research before building |
| 6 | Livestreaming | Urgent discovery and feasibility assessment |
| 7 | Sports-neutral app icon | Backlog |
| 8 | Missing watermark | Small, non-urgent bug fix |

### Priority 1: Make sure every highlight reaches the right child

Three of the five support tickets involve player-identification mistakes, including confusion between jersey numbers such as 4 and 14, and 1 and 11.

For a product that creates individual reels, this is a particularly important failure. A parent should not have to question whether the video they received actually belongs to their child.

I would first audit a sample of historical clips, compare the assigned player against a manually verified identity, and identify the conditions that cause errors. These could include similar numbers, poor lighting, players overlapping, or numbers being partially obscured.

I would then introduce a coach verification step for uncertain assignments, while allowing reliable, unambiguous matches to continue automatically.

The objective is not to make coaches review every clip. It is to involve them only where the system needs human judgement.

### Priority 2: Improve the journey from reel generation to reel opening

Approximately 30% of generated reels are never opened. The brief also mentions late-night notifications and thumbnails displaying the wrong child.

I would investigate whether the issue is caused by notification timing, unclear thumbnails, notification overload or delivery problems.

My initial experiments would include:
- Testing more appropriate notification timing.
- Making thumbnails and player identification clearer.
- Measuring delivery, open and share rates separately.
- Comparing engagement across clubs and notification timings.

The goal is to make sure that a highlight being generated actually translates into a parent seeing it.

### Priority 3: Measure engagement honestly

The reported 92% Reel Share Rate only considers reels that parents opened. It excludes the approximately 30% that were never opened.

If both figures use the same population and period, the implied overall share rate would be approximately:

**70% × 92% = 64.4%**

This is an illustrative calculation, not a confirmed metric. I would validate the definitions and denominators before using it as a reported KPI.

I would introduce a funnel covering:
- Reels generated.
- Reels successfully delivered.
- Reels opened.
- Reels shared.

This would help distinguish a content-generation problem from a delivery or engagement problem.

### Priority 4: Protect the auto-recap experience

The 90% Share button usage in weekly auto-recaps is encouraging. I would avoid disrupting an experience that is already delivering value.

Instead, I would focus on ensuring that the recap contains correctly assigned, approved highlights and reaches parents at an appropriate time.

### Why I would not immediately expand Reel Editor

The survey result of 58% suggests parents want more editing controls. However, only 6% opened the editor, and fewer than 1% of those users completed an edit.

I would not ignore the feedback, but I would investigate why parents are not completing edits. Is the editor difficult to discover? Is it too complicated? Do parents simply prefer receiving ready-made reels?

I would use interviews, usability testing and funnel analysis before investing in a larger editing experience.

### Livestreaming: A commercial priority, but not an unverified delivery promise

Ridgeline's $180,000 seasonal value makes its request commercially significant. I would treat the renewal risk seriously.

However, livestreaming introduces a different set of requirements from automated highlights: real-time video delivery, bandwidth, reliability, access controls, privacy, parental consent and ongoing support.

With renewals opening in six weeks, I would immediately:
1. Understand Carla's expectations and essential use cases.
2. Check whether other clubs share the same requirement.
3. Assess willingness to pay and commercial potential.
4. Ask engineering for a feasibility assessment and realistic timeline.
5. Explore whether a third-party streaming integration or limited pilot is viable.

I would not commit to a launch date until engineering has assessed what can realistically be delivered. Losing a major account is a genuine risk, but making a promise the product cannot fulfil creates a different and potentially larger trust problem.

**My proposed response to Carla:**

Hi Carla,

Thank you for sharing this. I understand why livestreaming matters to Ridgeline, particularly for families who cannot attend games and for players who want their matches to be accessible to college scouts.

We are actively evaluating this requirement, and I would like to understand your expected usage and priorities in more detail. Given your upcoming renewal timeline, I would prioritise a feasibility assessment with our engineering team and explore whether an existing streaming solution could help us address the need sooner.

I don't want to give you a delivery date before we have properly assessed the technical and operational requirements, but I do want to make sure your feedback receives urgent attention.

We value our partnership with Ridgeline and want to make commitments we can deliver reliably.

Best,  
Smriti

---

# TASK 2 — Product Specification

## Feature: Roster Verification and Safe Highlight Assignment

### Problem

SidelineReel uses AI to identify highlights and associate them with players using jersey numbers. However, the reported support cases show that incorrect number recognition can result in a highlight being assigned to the wrong child.

This affects the product's most important promise: giving every player their own highlights.

### Desired outcome

Improve the reliability of player assignment without creating unnecessary manual work for coaches.

The proposed solution is a confidence-based verification workflow in which AI handles reliable matches and coaches review uncertain ones.

## Proposed user journey

**1. Detect:** The system identifies a highlight and attempts to recognise the player's jersey number.

**2. Match:** The detected number is compared against the team's roster.

**3. Evaluate:** The system considers confidence and possible ambiguity.

**4. Verify:** Uncertain clips enter a coach review queue.

**5. Decide:** The coach confirms the suggested player, selects another player, marks the clip unidentified or rejects it.

**6. Distribute:** Only approved clips appear in individual reels and weekly recaps.

**7. Learn from feedback:** Parents can report an incorrect assignment using a "Not my kid" option. The clip is flagged for coach investigation.

## Scope

**Included**
- Jersey number detection output and roster matching.
- Confidence and ambiguity checks.
- Coach review queue.
- Player reassignment, confirmation and rejection.
- Unidentified clip handling.
- Parent reporting.
- Safe distribution to reels and recaps.
- Basic record of coach decisions.

**Not included**
- Building an entirely new computer vision model.
- Real-time livestreaming.
- Full video editing functionality.
- Facial recognition.
- Rebuilding the entire SidelineReel platform.

## Initial decision rules

These are proposed starting thresholds, to be calibrated using actual footage.

| Detection condition | System action |
|---|---|
| 90% or higher confidence, with no ambiguity | Eligible for automatic approval |
| 60–89% confidence | Send for coach review |
| Below 60% confidence | Hold for manual review |
| Duplicate jersey numbers | Always require manual review |
| Similar-number ambiguity | Require manual review regardless of confidence |
| Number cannot be identified | Do not automatically assign |

A high confidence score should never override an ambiguity warning.

## Human-in-the-loop approach

I would keep coaches responsible for uncertain assignments, not every assignment.

The review screen should show the clip, detected jersey number, suggested player, confidence and available roster options. Coaches should be able to correct a mistake in as few steps as possible.

Parents should be able to report an incorrect clip, but not directly reassign it. The disputed clip should be hidden from their visible reel while it is investigated.

This keeps human judgement where it matters without making the entire workflow dependent on manual review.

## Acceptance criteria

1. The system records the detected jersey number and clip information when available.
2. Detected numbers are matched against the correct team roster.
3. Low-confidence and ambiguous matches enter the coach review queue.
4. Coaches can confirm or change the assigned player.
5. Coaches can mark clips unidentified or reject them.
6. Unresolved and rejected clips are excluded from parent-facing reels and recaps.
7. Only authorised coaches can make decisions for their teams.
8. Parent reports flag the clip for investigation and hide the disputed clip while under review.
9. Coach actions are recorded with the user and timestamp.
10. Recaps can be sent on schedule using approved clips only.
11. Changes to clip status are reflected in the relevant reel and recap preview.

## Success metrics

| Metric | Proposed pilot target |
|---|---|
| Accuracy of automatically approved clips | At least 99%, verified through manual audits |
| Reduction in wrong-player complaints | 75% per 100 reels against baseline |
| Flagged clips reviewed before recap distribution | At least 80% |
| Typical coach review time | Within 3 minutes per game |

These are proposed pilot targets, not existing product performance.

I would also track the percentage of clips requiring manual review, unresolved clips at recap time, children receiving no approved highlights, parent reports and coach review completion.

## Main failure modes

**1. The AI confidently assigns a clip to the wrong player.**

A high confidence score does not guarantee correctness.

I would detect this through manual audits, parent reports, support tickets and assignment error rates. The response would be to recalibrate confidence thresholds, improve ambiguity checks and investigate recurring footage conditions.

**2. Coaches do not complete pending reviews.**

A verification system that creates too much work will not be adopted.

I would monitor pending queues, review completion, coach time and unresolved clips. I would simplify the interface, provide timely reminders and allow authorised team managers to assist.

Importantly, an unresolved clip should remain excluded rather than delaying the entire weekly recap.

## Rollout

- **Phase 1:** Audit historical footage and establish baseline accuracy.
- **Phase 2:** Pilot the workflow with a small group of clubs, including those that reported identification problems.
- **Phase 3:** Measure accuracy, coach workload and parent feedback.
- **Phase 4:** Expand once the workflow demonstrates reliable results without excessive manual effort.

---

# TASK 3 — Interactive Prototype

**Prototype:** https://claude.ai/artifact/VN6uHWAfM4LB4yNgHeMWJR

I chose to prototype the roster verification workflow because it addresses the highest-priority problem in my roadmap.

The prototype demonstrates the experience from the coach's perspective, followed by what the parent sees after verification.

### What it demonstrates

- A coach dashboard with match and review information.
- Sample match selection and a video upload interface.
- Simulated AI results showing jersey numbers, suggested players and confidence scores.
- A coach review flow to confirm, reassign, reject or mark a clip unidentified.
- A recap preview containing approved clips only.
- A parent-facing reel with a "Not my kid" reporting action.

### What is simulated

The prototype uses fictional players and predefined sample detection results. It does not run an actual computer vision model or recognise jersey numbers from uploaded footage.

I made this distinction intentionally. The objective was to demonstrate the proposed user experience, decision logic and interaction between coaches, AI and parents, rather than present an unbuilt AI capability as functional.

In production, this workflow would integrate with SidelineReel's existing video processing and player identification systems.

---

# TASK 4 — AI Workflow Note

I used AI tools to accelerate research organisation, explore product approaches and build the interactive prototype. However, I treated their suggestions as inputs to evaluate rather than decisions to accept automatically.

**Where I used AI:**
- Organising evidence from support tickets, survey responses and product metrics.
- Exploring roadmap priorities and trade-offs.
- Structuring the PRD and acceptance criteria.
- Identifying possible failure scenarios.
- Generating and refining the prototype.

**What remained my judgement:**

I made the final decisions on what to prioritise, why livestreaming should not be promised prematurely, where human verification is necessary and what should happen to clips that remain unresolved.

**One suggestion I rejected:**

An initial approach suggested flagging a very broad range of jersey numbers as potentially ambiguous. In practice, this could send too many clips to coaches and create more manual work than the problem warrants.

I would instead evaluate actual roster combinations, confidence, competing player candidates and historical error patterns. The goal is not simply to flag more clips; it is to identify the clips that genuinely need human attention.

---

# Final Thoughts

What interests me about SidelineReel is the combination of AI, product reliability and a very human use case.

A highlight may be only a few seconds of footage, but for a parent, it can be a moment they want to save and share. That makes getting the small details right particularly important.

My approach would be to understand where the product is falling short, use evidence to decide what deserves attention first, and build improvements that solve real user problems without introducing unnecessary complexity.

I believe good product management is not about building the most features. It is about knowing which problem matters most, understanding the trade-offs and making sure the solution genuinely works for the people using it.

**Smriti Aggarwal**
