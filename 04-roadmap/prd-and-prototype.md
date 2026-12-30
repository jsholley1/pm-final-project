# PRD & Prototype Sprint (Module 4)

# Curated Rail, Simplified PRD (StreamLine)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** A subscriber who opens the app to watch a title and doesn't want browsing to feel like work

## 1. The Big Picture
- **Vision:** A StreamLine subscriber opens the app and starts something worth watching from the first screen, without scrolling.
- **Press release:** Today StreamLine introduced Spotlight, a short row of hand-picked titles at the top of the home screen. Built for subscribers who open the app and want curated titles based on their interests, it replaces the scroll through thousands of titles with 8 editor-chosen picks, each playable on the viewer’s plan and none of them something they have already watched.
Choosing takes two steps: select a title, then press Play. Every pick comes from StreamLine’s editors, so the row stays fresh for people who have seen much of the catalog. StreamLine will measure whether longer, more satisfying sessions follow before expanding it.
- **Success metric:** Sessions reaching 30+ minutes
- **Guardrail:** Play-started sessions per subscriber per week

## 2. The Details
### User stories
- Story 1: Find. As a subscriber who opens StreamLine, I want a short row of hand-picked titles at the top of Home, so that I can choose without scrolling through thousands.
- • The rail is the first content row, with its first 4 titles visible without scrolling at 1920 x 1080 and 1280 x 720.
- • The rail shows 8 titles in fixed editorial order.
- • No filter, prompt or question appears before the rail.
- Story 2: Fresh picks. As a subscriber, I want the rail to skip titles I have finished or started, so that everything shown is worth a look.
- • No watched or in-progress title appears on the rail.
- • The rail still shows 8 titles whenever 8 or more unseen, playable titles remain in the pool.
- • Every title shown is playable for the viewer’s region and plan, and none has expired.
- Story 3: Start. As a subscriber ready to watch, I want to start a title from the rail in two steps, so that choosing never feels like work.
- • Selecting a title opens its detail panel, and Play opens playback: 2 selections from Home to playback.
- • Left and Right arrow keys move focus along the rail, and Enter selects, with no mouse needed.
- • Back from the detail panel returns to Home with focus on the same card.
### Screens to build
- Exactly three screens, switched with one useState value.
- Screen 1: Home (entry point)
- • Top bar with the StreamLine wordmark.
- • Prototype controls strip, for testing only: region (US / UK), plan (Basic / Premium), history (With watch history / No watch history), and a “simulate load error” toggle.
- • Spotlight rail: heading “Spotlight” and 8 poster cards in 2:3 ratio, each with its title below and a visible focus ring.
- • Two filler rows below the rail: “Continue watching”, showing the in-progress titles, and “All titles”, a long row that makes the scroll contrast visible.
- Screen 2: Title detail (feature core)
- • Backdrop and poster for the selected title, with Home dimmed behind it.
- • Title, rating badge, runtime, year and a one-line editorial description from the data file.
- • Primary Play button and a Back button.
- • Inline message area for “no longer available” (see Edge cases).
- Screen 3: Playback started (success)
- • Placeholder player frame with no video, showing “Now playing: [title]”.
- • Readout “Started in X seconds”, measured from Home load to Play.
- • Back to Home button.
### Functional requirements
- FR1	The rail is the first content row on Home, with no step before it.
- FR2	The rail shows up to 8 titles from an editorial pool of 24, in fixed editorial order, with no ranking logic.
- FR3	Only titles that match the selected region and plan, and whose expiry date is after today, appear.
- FR4	No watched or in-progress title appears; the next unseen eligible pool titles fill the rail up to 8.
- FR5	Home to playback takes at most 2 selections (title, then Play); arrow keys and Enter work.
- FR6	Back from the detail panel returns focus to the same rail card.
### Smart behaviors (Situation → Outcome)
- Home loads for a viewer with 8 or more unseen eligible titles	The rail shows the first 8 unseen eligible titles in editorial order.
- A candidate fails region, plan or expiry	It is dropped silently and the next eligible candidate takes its slot.
- A candidate is watched or in progress	It is dropped and the next unseen eligible candidate takes its slot.
- History is switched to No watch history	Nothing is excluded for being seen; the rail shows the first 8 eligible titles.
- Fewer than 8 but at least 4 unseen eligible titles remain	The rail shows what remains.
- Fewer than 4 unseen eligible titles remain (Should)	The whole rail is hidden and Home shows only the filler rows.
- The simulated load error is on (Should)	The rail is hidden with no error message shown to the viewer.
- Viewer selects a title	Screen 2 opens for that title, with Play focused.
- Viewer presses Back on Screen 2	Home returns with focus on the same rail card.
- Viewer presses Play on a valid title	Screen 3 opens and shows time from Home load to Play.
- Viewer presses Play on a title that has just become ineligible	Playback is blocked, a message shows on Screen 2, and the title leaves the rail.
### Technical constraints
- • No external APIs and no network calls; titles and watch history come from hardcoded arrays.
- • No login, accounts or real profiles; the history and control switches are useState values.
- • useState only: no reducers, global store, context, router or browser storage.
- • No real video and no remote images; posters are generated gradients with the title as text.
- • No personalization, taste scoring or ranking logic; the only per-viewer logic is removing seen and ineligible titles.
- • No admin or editorial tool; changing the list means editing the array.
- • No analytics SDK; the time-to-play readout is the only measurement.

## 3. The Logistics
### Features out
- • Personalized Spotlight Queue: a separate spike and PRD; this build tests editorial picks with seen titles removed.
- • Advanced Filter Engine, Hidden Gem Badge, “Why You’ll Love This” label, Mood-Based Entry Point, Curator Profiles: none shortens the scroll for this persona in this sprint.
- • Spotlight Digest Email, Watch Party, Offline Download: they act outside the moment of browsing Home or serve other users.
- • Multiple rails, autoplay trailers on focus, and an editorial tool with approval workflows.
### Edge cases & safety guard
- Fewer than 4 unseen eligible titles remain
- A viewer has seen most of the 24-title pool
- A title expires between render and Play
- A title is marked both watched and in progress
- A title has no rating, runtime or description
- The same title appears twice in the pool
- The focused card is removed after Back
- Every word on a card or detail panel comes from the hardcoded title array, and every seen or in-progress flag comes from the seeded history array. The prototype generates no text and infers no viewing behavior, so no synopsis, rating, availability or history is invented. Because the maturity filter is not built, do not show the prototype on a Kids profile.
- Decision log
### Decision log
- Remove seen titles with a per-viewer filter, but keep editorial order and add no ranking.
- Use play-started sessions per week as the guardrail, and read churn later from a post-launch holdout.
### Evals
- Accuracy	100% of rendered rail titles are playable and unseen; the rail shows 8 whenever 8 or more qualify.	8-combination matrix: 2 regions x 2 plans x 2 history modes. The 24-title pool is seeded with 2 expired, 2 UK-only and 2 Premium-only titles, and history marks 10 titles as watched or in progress.
- Time on task	Median time from Home load to Play of 15 seconds or less, and at least 50% faster than a control prototype with no rail.	At least 5 testers per version, recruited from current StreamLine subscribers, on the task “start something to watch”, read from the Screen 3 timer.
- Safety triggers	100% of seeded unplayable titles are blocked at Play, and 0 reach Screen 3.	Seed each case (expired, wrong region, wrong plan) and press Play on it; each must show the block message.

## MoSCoW scope
- **Must:** One short rail as the first content row of Home. 8 titles visible before any scrolling starts.; Human-picked titles from an editorial pool of at least 24. The pool must be large enough that the rail still fills to 8 after step 4 removes titles the viewer has seen.; Only titles the viewer can play. Filter by region and plan, and drop expired titles. A dead-end tap sends the viewer straight back to scrolling.; Exclude titles already watched or in progress. Your persona is a long-time subscriber who opens the app most evenings, so a rail of things they've finished brings the scroll back.; Select and play from the rail in 2 steps or fewer, with remote and keyboard navigation working.
- **Should:** Profile maturity filter (release gate: Kids profiles must never see unsuitable titles).; Hide the rail if fewer than 4 eligible titles remain or it fails to load (release gate: no empty row at the top of Home).; Event tracking and a holdout group (release gate: rail impressions, selects, play starts, and whether a session reaches 30 minutes, with random assignment by account).; Change the list without an app release, with scheduled rotation. This is first in line to promote. A nightly viewer sees the same 8 titles every evening otherwise, and the rail goes stale within days.; A basic view of rail select-to-play rates.; A second platform, after the first one with the most sessions.
- **Could:** Hand-picked lists by segment, such as genre groups, as a preview of personalization.; A one-line static editorial tagline per title.; A "not interested" control.; A time-of-day or "tonight" framing with seasonal or themed lists.
- **Won't (now):** Personalized ranking (Personalized Spotlight Queue).; Advanced Filter Engine, Hidden Gem Badge, "Why You'll Love This" label, Mood-Based Entry Point, Curator Profiles.; Digest Email, Watch Party, Offline Download.; Multiple rails, autoplay trailers on focus, and an editorial tool with approval workflows.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.


## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** Spotlight Curated Rail - One rail near the top of the home screen. About 8 to 12 titles in the first or second row, so the short list appears before any scrolling starts.
- **My finalized Must-Haves (after overriding the AI):** One rail near the top of the home screen. About 8 to 12 titles in the first or second row, so the short list appears before any scrolling starts.
A hand-picked list the team can change without an app release. A config file or simple admin setting is enough. It bypasses the algorithm, so it's just editorial order.
Select a title and go to playback. One step from the rail to the title page or play, with remote and keyboard navigation working on TV and web.
Only titles the viewer can watch. Filter by region and plan, and drop expired titles automatically. A rail that shows unplayable titles fails the persona outright.
Respect profile maturity settings. Kids and restricted profiles never see unsuitable titles.
Hide the rail if the list is empty or fails to load. An empty rail is added clutter.
- **What I demoted from Must → Should/Won’t, and why:** None

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** Every title on the rail must be playable and appropriate, or the rail can't be trusted.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** I didn't see any gaps
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://lovable.dev/preview/10L3mEjIpAxFH7TxqWc3ksColpluqwUb


