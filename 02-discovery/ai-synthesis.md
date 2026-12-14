# AI Synthesis, Product Health & Insights Summary (Module 2)

# AI Synthesis, Product Health & Insights Summary (Module 2)

## Responses
- **Moment of misery / red flag #1 (e.g., “user gave up after 3 tries”):** User scrolled 20 min and found nothing and has gone back to DVD
- **Moment of misery / red flag #2:** User cancelled last year because of too many titles to scroll through.
- **Moment of misery / red flag #3:** Users get anxious because of the number of titles and just want it to recommend something.
- **Product Health & Insights Summary (the AI's output):** # Product Health & Insights Summary

## Executive Summary

The core streaming engine is mostly functional, but reliability breaks down where users move between devices or wait on Smart TVs, and those breaks end viewing sessions that had already started. The bigger and more widespread problem is in the experience: users say a large catalog, recommendations that repeat themselves and search that only matches exact titles leave them unable to choose anything, and some have cancelled or left for a competitor because of it. Fixing the technical problems will stop the product losing sessions it already has, but it won't fix the deeper issue of users not trusting the product to help them find something worth watching.

## Thematic Synthesis

### 1. Discovery & User Experience

This is the most common theme in the research. Users don't struggle to find *content*; they struggle to find content that *matters to them*. Users describe the size of the catalog as a burden rather than a benefit. They respond in three ways: they browse and leave without watching, they fall back on familiar titles, or they leave the platform. The ways of finding content (search, browsing and the home screen) are built around titles and new releases. They don't support how users actually describe what they want, which is by mood, occasion or feeling. Autoplay trailers add a sensory annoyance at the very moment a user is trying to decide.

- **Choice overload and decision paralysis (Critical).** Users scroll for long periods and leave without watching. Some only re-watch familiar shows, and half of an older focus group said the volume of choice made them anxious. This is directly linked to one cancellation and to sessions abandoned in favour of physical media.
- **Search fails on descriptive queries (High; logged as Medium).** Search only works on exact titles, so queries like "slow quiet French drama" return irrelevant results. The impact is larger than the bug rating suggests because search is the main fallback when browsing fails.
- **No mood- or context-based browsing (Medium).** Users have no way to browse for an occasion (for example, "quiet Sunday" or "book club pick"). The home screen leans toward loud, new releases, which puts off less engaged and older viewers.
- **Autoplay trailer audio is intrusive and can't be turned off (Medium).** Trailers play at full volume regardless of the user's volume setting, and there's no setting to disable autoplay. One power user now keeps the TV muted and reported five interruptions in a single session.

### 2. Algorithmic Curation

The recommendation system is seen as narrow and self-serving. Users report that it treats a single viewing as a fixed genre preference, which produces repetitive suggestions from the same franchise. They also believe it is designed to keep them scrolling rather than to help them watch something good. Several users contrast it unfavourably with human curation, whether from friends, from editors in the past, or from a competitor's hand-picked emails, which one former subscriber now acts on every week.

- **Low-diversity "Because you watched" recommendations (High).** One title leads to near-duplicate sequels from the same franchise. Users describe this as repetitive and reductive ("I'm not a genre, I'm a person").
- **Algorithm seen as optimising for engagement rather than quality (High).** Users trust recommendations from friends more than the platform's. This is linked to cancellation: one lapsed subscriber moved to a competitor that sends a small number of hand-curated picks.
- **No editorial or human curation (Medium).** Users said they miss having "hidden gems" surfaced for them, and want to be told what is good tonight rather than shown more options.

### 3. Platform Sync

Moving between devices is the platform's weakest technical area. State doesn't carry over between mobile, tablet and TV. Users lose saved titles and their place in content, and the research shows this ends viewing outright rather than just inconvenancing people. The problem has the highest support volume in the dataset.

- **Watchlist ("My List") doesn't sync across devices (Critical).** Titles added on mobile don't appear on TV. There were more than 340 support tickets this quarter, and users report never finding the title again.
- **Resume position not saved across devices (High).** Titles restart from 0:00 on a different device. This is the top driver of "couldn't finish" complaints, and users report giving up on long-form content such as documentaries partway through.

### 4. Technical Stability

Core playback is mostly stable, but there are serious failures on certain Smart TV platforms. These failures happen exactly when a user has committed to watching, so a technical fault becomes a session lost to a competitor. Slow launch times on older hardware add to the perception that the app is sluggish.

- **Playback drops to the home screen after about 60 seconds of buffering on Samsung Tizen 2021+ TVs (High).** It reproduces in 7 of 10 attempts. Users report giving up and switching to YouTube.
- **Slow cold start on older TVs (Medium).** The app takes about 11 seconds on average to launch, so users see it as "slow to open."

**Minor Technical Debt (Low):** subtitle timing drifts on titles over 90 minutes, cover-art thumbnails sometimes fail to load on slow connections, and the Continue Watching row shows finished titles for up to 48 hours.
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes, it highlighted that users find the size of the catalog a struggle to utilize and want a more curated experience.
- **Did it smooth over a critical frustration into a generic bullet point?:** No, I think it highlighted the pain points well.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** No
- **Logic leak / hallucination #1 (e.g., “AI suggested a new search bar feature, roadmap leak”):** I did not find any specific hallucinations
- **Logic leak / hallucination #2:** None
