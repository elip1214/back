# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

About 12 friends of Eli's, invited by a link in a group text. They open it on their phones, usually once, read the two trip options, check what each costs from their city, and vote.

## Product Purpose

A one-page site that helps Eli choose between two bachelor party trips (Bourbon Trail in Kentucky, or Mountains 2–3 hrs from Boston) and the weekend. Votes go to a Google Form. The votes inform the decision; Eli makes the final call. Success means every invited friend votes, with a trip choice and the weekends that work for them.

## Operating Context

- Reached from a group text link, so the Open Graph preview (`images/preview.jpg`, 1200×630) is the first impression.
- Phone first, designed at 390 wide. Desktop only has to not break: a centered 430 column.
- Hosted on GitHub Pages at https://elip1214.github.io/back/. Eli merges pull requests and manages Pages.
- Responses are read in the Google Form, not on the site.

## Capabilities and Constraints

- One static `index.html` with inline CSS and JS. No framework, no build step.
- Sections in order: hero scroll animation and title, the two trips, what it costs you, vote.
- Hero: scrolling steps through `images/frames/frame-01.jpg` to `frame-25.jpg`, then pulls back to the whole of `images/hero.jpg`, a JPEG copy of `images/hero.png` (frame-25 is its center crop). Whole images must show uncropped on both phone and desktop. Reduced motion shows `hero.jpg` as a still. This was chosen by Eli after the brief, which had said `hero.png` was unused.
- Cost estimator: city (Boston, NYC, LA, Chicago, Montreal) and month (June, July 4th) toggles; per-person line items and low–high totals from the tables in the brief.
- Vote form posts to the Google Form with `no-cors`. Entry IDs and answer values must match the form exactly, including en dashes. Name and trip choice are required.
- Open decision: what the site becomes after voting closes (retired, or turned into the chosen trip's info page) is undecided.

## Brand Commitments

- Name: "Eli's Bachelor Party". Voice: Eli's own, plain and first person ("help me choose", "Questions? Text Eli.").
- `bachelor-party-site-brief-2.md` is the binding spec. Its copy is used word for word; no taglines, intros or extra text.
- The intro under the title is Eli's own message (December 2026). It replaced the brief's "Two options...", "Vote at the end." and trips intro lines; keep it word for word. The link preview description still uses "Two options for the bachelor party, help me choose."
- Ask Eli before changing anything about the design or content.
- The look was redesigned with Eli's approval in December 2026 and is recorded in `DESIGN.md`; it replaces the brief's original visual spec. No cream or light backgrounds.

## Evidence on Hand

- Copy, itineraries, cost tables and Google Form field IDs: `bachelor-party-site-brief-2.md`, implemented in `index.html`.
- Images: `images/frames/` (25 animation stills), `images/hero.png` (full group at the signpost), `images/barrel.png` and `images/mountain.png` (trip icons, transparent), `images/preview.jpg` (link preview).
- No testimonials, reviews, bookings or confirmed venues exist. Mountains location is TBD; costs are estimates. Do not invent any.

## Product Principles

- The vote is the point: every section should help a friend pick a trip and weekend, then submit.
- Costs are honest estimates shown per person from the friend's own city.
- Eli's brief and words win over design taste.
- It must work on any friend's phone on the first tap from a group text.

## Name gate
The site opens on a name screen ("Please enter your name"). The name must be on the guest list (`GUESTS` at the top of `index.html`; a first name alone works). A matching name plays an envelope addressed to that person, which flips to its back ("Eli's Bachelor Party", wax seal) and opens into the page. The name is remembered on that device, so return visits skip the gate. It is a soft gate: the guest list is readable in the page source.
