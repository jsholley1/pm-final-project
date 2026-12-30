# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A subscriber who opens the app to watch a title and doesn't want browsing to feel like work.
- **Primary success metric (M3), your leading indicator:** The primary success metric is the sessions reaching 30+ minutes increasing by 3%.
- **Moment of misery (M2), the specific friction blocking the goal:** Having to scroll through thousands of offerings to make a selection.
- **Guardrail metric (M3), what must not drop or break:** The guardrail metric is the sessions per week and must not fall below the weighted average between all segments of users of 2.6x per week

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** A1, A9 - Would reduce the need for scrolling through all the titles and shouldn't take long to develop.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I changed the A9 - advanced filter from 2/3 to 3/3 as I feel it would still provide the user the ability to narrow titles by some search preferences.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No, it valued both sales requests at 1.  I felt it undervalued the engineer request for an advanced feature that would produce value of 3 instead of 2.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** No, I don't think so.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** A1 - Spotlight Curated Rail and then A5 - Spike
- **What I cut, and the “no” I’m protecting the scope from:** A4, A6, A7, A8, A9, A10.  I am protecting the scope from time sinkers.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://claude.ai/artifact/JCLX4QM8gUY1dokbjBeUbW


# Feature Roadmap, Module 4 · StreamLine Spotlight

**Team:** 2 engineers + 1 designer

## Strategic anchors
- **Persona:** A subscriber who opens the app to watch a title and doesn't want browsing to feel like work.
- **Primary metric:** Percent of Sessions over 30+ minutes
- **Moment of misery:** Scrolling through thousands of titles
- **Guardrail:** sessions per week

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| A1 Spotlight Curated Rail | 3 | 2 | Fill-In | Now | It cuts the scroll at the moment of misery and ships in the sprint, but one list for everyone limits how many sessions it pushes past 30 minutes. |
| A2 'Why You'll Love This' Label | 2 | 4 | Time Sinker | Cut | It helps only after the viewer has found a title, hover fails on a TV, and the AI reasons add cost. |
| A3 Hidden Gem Badge | 2 | 2 | Fill-In | Later | It adds a signal to scan, and low-viewcount titles risk early abandonment, which could pull the primary metric down. |
| A4 Mood-Based Entry Point | 2 | 4 | Time Sinker | Cut | It puts a question between the viewer and their title and needs the whole catalog tagged by mood. |
| A5 Personalized Spotlight Queue | 5 | 4 | Major Project | Next | A ready pick that matches taste removes the scroll and cuts early bail-outs, which is what pushes the share of 30+ minute sessions up, but it won't fit in 3 weeks. |
| A6 Spotlight Digest Email | 2 | 3 | Time Sinker | Cut | It works outside the app, where the scrolling happens, and mostly lifts sessions per week, which is your guardrail and not your primary metric. |
| A7 Curator Profiles | 2 | 4 | Time Sinker | Cut | Following curators is more browsing and needs profiles and editorial operations. |
| A8 Watch Party (Spotlight) | 1 | 5 | Time Sinker | Cut | Group sessions run long, but it's a Sales request and a heavy build for a use case this persona doesn't have. |
| A9 Advanced Filter Engine | 3 | 3 | Time Sinker | Cut | Filters shrink thousands of titles to a manageable set, but they are opt-in work, so it ranks below A1 for a viewer who doesn't want browsing to feel like work. |
| A10 Offline Download (Spotlight) | 1 | 4 | Time Sinker | Cut | It does nothing for the scroll and adds DRM and licensing complexity. |

## Roadmap
### NOW, 3-week sprint
- **A1 Spotlight Curated Rail**, It cuts the scroll at the moment of misery and ships in the sprint, but one list for everyone limits how many sessions it pushes past 30 minutes.

### NEXT, following 1-2 sprints
- **A5 Personalized Spotlight Queue**, A ready pick that matches taste removes the scroll and cuts early bail-outs, which is what pushes the share of 30+ minute sessions up, but it won't fit in 3 weeks.

### LATER, backlog
- **A3 Hidden Gem Badge**, It adds a signal to scan, and low-viewcount titles risk early abandonment, which could pull the primary metric down.

### ✂ Cut List
- **A2 'Why You'll Love This' Label**, It helps only after the viewer has found a title, hover fails on a TV, and the AI reasons add cost.
- **A4 Mood-Based Entry Point**, It puts a question between the viewer and their title and needs the whole catalog tagged by mood.
- **A6 Spotlight Digest Email**, It works outside the app, where the scrolling happens, and mostly lifts sessions per week, which is your guardrail and not your primary metric.
- **A7 Curator Profiles**, Following curators is more browsing and needs profiles and editorial operations.
- **A8 Watch Party (Spotlight)**, Group sessions run long, but it's a Sales request and a heavy build for a use case this persona doesn't have.
- **A9 Advanced Filter Engine**, Filters shrink thousands of titles to a manageable set, but they are opt-in work, so it ranks below A1 for a viewer who doesn't want browsing to feel like work.
- **A10 Offline Download (Spotlight)**, It does nothing for the scroll and adds DRM and licensing complexity.
