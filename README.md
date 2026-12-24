# NextSignal — Signal to Roadmap

**[Open the interactive demo →](https://poojaahegde.github.io/signal-to-roadmap/)**

Turn customer feedback into a traceable Now / Next / Later roadmap. This portfolio demo starts with fictional feedback and runs entirely in your browser.

1. Open the sample workspace and add or import sample CSV/TXT feedback.
2. Review keyword-based suggestions and build your roadmap.
3. Edit cards, change lanes, inspect source feedback, and export your plan.

Changes stay in browser storage. **Reset sample** restores the fictional workspace. Use fictional data when exploring.

## One account, four votes?

I wanted to see whether a team could challenge a ranking without reopening every source. Four mentions can reflect one persistent customer. That’s why I kept source text visible and made the roadmap lanes editable.

**What I know so far.** My former manager told me he uses NextSignal to track feedback. That is one person’s report. I haven’t measured team adoption or time saved. [Read the changelog](https://poojahegdeportfolio.netlify.app/cases/signal-to-roadmap#changelog).

## Trace one decision

[Import](dashboard/src/importFeedback.ts) → [build roadmap suggestions](dashboard/src/roadmapBuilder.ts) → [review and edit](dashboard/src/SimpleWorkspace.tsx). Test a repeated complaint across several messages. Compare the evidence behind the count before accepting its position.

[Earlier dashboard checks](dashboard/check.mjs) cover analysis, lane changes and mocked cloud behavior. They do not establish production account isolation.

## Hosting and privacy

The [public demo files](docs/) run on GitHub Pages. The demo has no sign-in, Supabase connection, API keys, or analytics. Files are read locally and feedback is never uploaded. The former Cloudflare deployment has been removed.

Grouping uses keyword rules. Suggested priorities are starting points for human review. Counts represent feedback records rather than unique customers.

## Project source

The original application source is in [dashboard/](dashboard/), with [setup instructions](dashboard/SETUP.md). The earlier experimental Python and Next.js code in [backend/](backend/) and [frontend/](frontend/) is separate. Private accounts are outside the scope of the portfolio demo.

Built by Pooja Hegde. Customer adoption and business outcomes have not yet been measured.


<!-- portfolio-reuse-policy -->
> **Portfolio review · reuse policy**  
> Copyright (c) 2026 Pooja Hegde for her original work. Public visibility is for inspection; reuse, copying, modification, and redistribution require written permission except where existing licenses or law permit them. GitHub viewing and forking rights remain unaffected. See [copyright and reuse policy](COPYRIGHT.md).
<!-- /portfolio-reuse-policy -->
