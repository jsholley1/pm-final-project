# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Users must scroll through thousands of titles to find something that interests them and are leaving the service in frustration, as evidenced by the sessions reaching 30+ minutes dropping 8 points in 6 months, and the retention rate dropping from M0 = 100% to M6 = 16%. I believe that by highlighting a narrow list of titles that targets their interests or mood, the person that signs on in the evenings to watch an offering and relax without spending too much time scrolling through titles to find something of interest will stay engaged as measured by an increase in retention rate of 10% in each M1, M2, and M3. I will protect the churn rate and will make a go/no-go decision after 3 months of data.
- **From M3, your primary success metric & guardrail metric:** The primary success metric is the retention rate increasing month over month. The guardrail metric is the churn rate. The churn rate should not start increasing after the new feature.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Spotlight Curated Rail - One rail near the top of the home screen. About 8 to 12 titles in the first or second row, so the short list appears before any scrolling starts.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Spotlight Curated Rail - One rail near the top of the home screen. About 8 to 12 titles in the first or second row, so the short list appears before any scrolling starts.
- **Persona pull your M2 persona:** A subscriber who opens the app to watch a title and doesn't want browsing to feel like work.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** By removing the friction point, the user will find it faster and easier to find an offering they want to watch, thus improving retention by not leaving the service for a competitor without that same friction, improving LTR by having the customer continue to use the service and on a more regular basis, and reduce churn by the customer not leaving altogether for a different service.
- **Primary success metric the one number that defines success, from M3:** The primary success metric is the retention rate increasing month over month.
- **Baseline rate today's rate of your primary metric, from your M3 data:** The current M0 - M1 retention rate is 63%
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** The guardrail metric is the churn rate. The churn rate should not increase by over 5% after the new feature.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** M0 - M1 retention increases by 5%
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 1418
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 for 3 months
- **Significance threshold p < 0.05 is standard, explain any deviation:** p<0.05

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Having to scroll through thousands of offerings to make a selection is leading to reduction in retention.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Screens to build
Exactly three screens, switched with one useState value.
Screen 1: Home (entry point)
• Top bar with the StreamLine wordmark and an Adult / Kids profile switcher.
• Prototype controls strip: region (US / UK), plan (Basic / Premium), and a “simulate load error” toggle, for testing only.
• Spotlight rail: heading “Spotlight” and 8 poster cards in 2:3 ratio, each with its title below and a visible focus ring.
• Two static filler rows below the rail (“Continue watching”, “All titles”) so the scroll contrast is visible.
Screen 2: Title detail (feature core)
• Backdrop and poster for the selected title, with the home screen dimmed behind it.
• Title, rating badge, runtime, year and a one-line editorial description from the data file.
• Primary Play button and a Back button.
• Inline message area for “no longer available” (see Edge cases).
Screen 3: Playback started (success)
• Placeholder player frame (no video) with “Now playing: [title]”.
• Readout “Started in X seconds”, measured from home load to Play.
• Back to home button.
Functional requirements
All eight come from the MUST HAVE list.
ID	Requirement	Pass test
FR1	The rail is the first content row on Home.	First 4 cards visible with no scroll at 1280 x 720.
FR2	The rail shows up to 8 titles from a hardcoded editorial array of 12 candidates, in fixed order, with no ranking logic.	Order matches the array on every load.
FR3	Home to playback takes at most 2 selections (title, then Play); arrow keys and Enter work.	A tester reaches playback in 2 selections with no mouse.
FR4	Only titles that match the selected region and plan, and whose expiry date is after today, appear.	0 violations across the test matrix.
FR5	A Kids profile shows only titles rated PG or below; a title with no rating is excluded for every profile.	0 non-PG titles on Kids.
FR6	If fewer than 4 eligible titles remain, or the simulated load error is on, the rail is not rendered at all.	No heading and no empty container in the DOM.
FR7	When ineligible titles are removed, the next eligible candidates fill the rail up to 8.	Rail shows 8 whenever 8 or more are eligible.
FR8	Play re-checks availability and rating. A failing title blocks playback and is removed from the rail.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** All prior screens that allow the user to scroll through all the titles.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that one rail near the top of the home screen. About 8 to 12 titles in the first or second row, so the short list appears before any scrolling starts for A subscriber who opens the app to watch a title and doesn't want browsing to feel like work will result in  the user will find it faster and easier to find an offering they want to watch, thus improving retention by not leaving the service for a competitor without that same friction, improving LTR by having the customer continue to use the service and on a more regular basis, and reduce churn by the customer not leaving altogether for a different service, 
as measured by a 5% change in month over month retention within 3 months.
We will protect the churn rate and it should not increase by over 5% after the new feature throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if month over month retention improves by ≥ 5% at p < 0.05
and churn rate does not reach 5% after 3 months.

We will ITERATE if direction is positive but lift is below the MDE.

We will KILL if the primary metric shows no improvement or moves negatively.
The read date is fixed at the end of 3 months, no results reviewed before this date.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter to define was the churn rate.  It was difficult to decide on a percentage but didn't change my hypothesis.

