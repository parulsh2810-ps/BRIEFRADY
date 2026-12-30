# BriefReady

BriefReady turns a client website request into an editable, evidence-linked draft brief. It is built for a judge to open and try without an account.

## Run it

Open `index.html` in a browser, or publish this folder as a static site on a host such as Vercel. The app has no build step, account, server, or API key. Deploy the project to a public URL before submitting; this repository itself does not create or host that URL.

## Round 2 feature list

- Paste a client request and choose a website project type.
- Generate a draft with source-backed confirmed details and separate unclear wording.
- Check off the six deliverable details: pages, features, content ownership, deadline, budget, and definition of done.
- Show a readiness percentage based on checked checklist items.
- Present up to five client questions, with blocking decisions first.
- Edit the draft items and questions in place.
- Copy the full brief or use the browser's Save as PDF print flow.
- Try the supplied bakery example from the sample button.

## Technology and implementation

- Semantic HTML, CSS, and vanilla JavaScript in one static page.
- Local phrase matching uses the original pasted text as evidence. Recognized evidence is displayed beside the item; a quote is never generated from outside the input.
- Ambiguous design adjectives are called out for clarification. The UI explicitly asks the user to review the draft.
- No persistence, model, external service, analytics, or credentials are used. Request text remains in the current browser page.

## Changes from the Round 1 plan

- Replaced the proposed Next.js, LLM, Zod, and Supabase stack with a static browser MVP so the central workflow can be opened and tried without setup or secrets.
- Replaced AI extraction with conservative phrase matching. It supports a small set of common website terms and does not understand arbitrary requests; the interface makes this limitation clear.
- Deferred saved versions, reply merging, and automated contradiction detection. The current version exposes editable questions and asks the user to confirm details with the client.
- Added a no-account bakery sample and browser-based PDF export to make the core demo easy to evaluate.

## Three meaningful Round 3 improvements

1. Add a server-side LLM extraction route with schema validation and exact normalized quote matching; route unsupported claims to unclear and keep user approval required.
2. Add reply re-analysis with version history and explicit conflict resolution, so a later client answer cannot silently overwrite an earlier requirement.
3. Add persistent, shareable briefs with a consent-based client confirmation link and exportable approved PDF.

## Current limits

This is a demonstrable frontend MVP, not the originally proposed LLM-backed product. The current phrase matcher has limited coverage, checklist completion is user-controlled, and changes are not saved after refresh. A public deployment and repository URL must be created and verified before submission.
