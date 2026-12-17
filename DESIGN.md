---
name: Eli's Bachelor Party
description: A party-invite page done at Apple Invites and Airbnb polish, tinted by the event's own painting.
colors:
  ground: "#120E0B"
  scrim: "#0E0B08"
  text: "#F7F2EA"
  text-secondary: "rgba(247, 242, 234, 0.80)"
  text-muted: "rgba(247, 242, 234, 0.68)"
  panel: "rgba(18, 14, 11, 0.62)"
  line: "rgba(247, 242, 234, 0.12)"
  line-strong: "rgba(247, 242, 234, 0.22)"
  ink: "#17120E"
  bourbon-amber: "#E8A057"
  lake-blue: "#86BFD3"
typography:
  display:
    fontFamily: "Rye, Georgia, serif"
    fontSize: "38px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "0"
  headline:
    fontFamily: "Rye, Georgia, serif"
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0"
  title:
    fontFamily: "Rye, Georgia, serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "0"
  lead:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 650
    lineHeight: 1.5
  small:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  panel: "20px"
  field: "14px"
  track: "12px"
  segment: "9px"
  box: "7px"
  pill: "999px"
spacing:
  section-y: "40px"
  side: "20px"
  panel: "20px"
  stack: "26px"
  gap-sm: "8px"
  gap-md: "14px"
components:
  button-primary:
    backgroundColor: "{colors.text}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    height: "54px"
    width: "100%"
  chip:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    rounded: "{rounded.pill}"
    height: "44px"
  chip-selected:
    backgroundColor: "{colors.text}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    height: "44px"
  segmented-track:
    backgroundColor: "rgba(247, 242, 234, 0.10)"
    rounded: "{rounded.track}"
    padding: "3px"
  segment-selected:
    backgroundColor: "{colors.text}"
    textColor: "{colors.ink}"
    rounded: "{rounded.segment}"
    height: "40px"
  panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.panel}"
    padding: "20px"
  input:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.field}"
    padding: "0 16px"
    height: "50px"
  option-row:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.field}"
    padding: "10px 16px"
    height: "54px"
---

# Design System: Eli's Bachelor Party

## Overview
**Creative North Star: "The Invite, Done Right"**

The page is the familiar party invite, built to the polish of Apple Invites and an Airbnb listing rather than reinvented. The event's own painting sets the mood: a blurred, darkened copy of it sits behind everything, so the whole page takes its warmth from the art. Detail sections read like a listing (an itinerary, a clean price breakdown), and the vote reads like an iOS settings form.

Energy comes from the hero scroll and the painting, not from decoration. Everything after the hero is calm, legible and quick on a phone, because friends need to read costs and vote in a minute. Confirmed rejections: anything corporate, cheesy party decoration, matchup clichés, and style that gets in the way on a phone.

**Key Characteristics:**
- Painting-tinted dark ground under a scrim, never a flat or light background.
- Rye wood type for headings, trip names and the two action pills, like the painting's signpost; system sans for everything people read or fill in.
- Rounded translucent-dark panels with hairline rows.
- One action color: envelope-paper pills with dark brown text.
- Trip colors mark ownership only: day labels, total figures, dots.

## Colors
A warm near-black page, tinted by the art, with near-white text and two trip colors used sparingly.

### Primary
- **Invite White** (#F7F2EA): all primary text.
- **Envelope Paper** (#F0B868): the action color, taken from Eli's envelope painting. Fills selected chips and segments, checked indicators, and the Open, Submit and sticky Vote pills. Chosen by Eli in December 2026 over the earlier white.
- **Paper Ink** (#2E1A0A): text and checks on Envelope Paper (9:1).

### Secondary
- **Bourbon Amber** (#E8A057): Bourbon Trail day labels, its cost dot and total, its vote label.
- **Lake Blue** (#86BFD3): Mountains day labels, its cost dot and total, its vote label.

### Neutral
- **Night Ground** (#120E0B): page base under the backdrop and the browser theme color.
- **Scrim** (#0E0B08): darkens the blurred painting from 66% at the top of the screen to 86% at the bottom.
- **Panel Smoke** (rgba(18, 14, 11, 0.62)): every panel, input and grouped list.
- **Secondary Text** (80% Invite White): subtitles, itinerary text, intro.
- **Muted Text** (68% Invite White): notes, hints and helper lines.
- **Hairline** (12% Invite White) and **Strong Hairline** (22% Invite White): row dividers, and chip borders and total rules.
- **Ink** (#17120E): text on the amber selection highlight.

### Named Rules
**The Painting Sets the Tone Rule.** The page ground is always the blurred hero painting under the scrim; never replace it with a flat color, a gradient of its own, or anything light.

**The Two Trip Colors Rule.** Bourbon amber and lake blue only say which trip something belongs to. They never fill buttons, panels or backgrounds; buttons use Envelope Paper, the lighter paper tone, instead.

**The 4.5 Floor Rule.** Muted text sits at 68% white and the scrim starts at 66%, the minimum that keeps it at 4.5:1 over the lightest part of the painting. Don't lighten either.

## Typography
**Display Font:** Rye (Google Fonts, self-hosted at assets/fonts/rye-400-latin.woff2), a single-weight wood-type face that matches the painting's signpost. Added at Eli's request in December 2026 to make the page more fun. Always weight 400, no synthetic bold, no tracking.
**Body Font:** the platform system sans (SF Pro Text on iPhone, Roboto or Segoe UI elsewhere) for all reading and form text.

**The Blend Rule.** Rye only goes on short display text: the title, section headings, trip names (trip and cost panels, the vote options), the a./b. marks in the letter, the thanks line, and the Submit and Vote pills. Body copy, labels, figures and inputs stay in the system sans.

### Hierarchy
- **Display** (Rye 400, 38, 1.1): the page title only, balanced across lines.
- **Headline** (Rye 400, 26, 1.2): section headings.
- **Title** (Rye 400, 20, 1.25): trip names in trip and cost panels; 18 in the vote options.
- **Lead** (400, 18, 1.4): the line under the title.
- **Body** (400, 16, 1.5): intro and itinerary text.
- **Label** (650, 15): form group labels, day names, chip text. Submit and Vote pills are Rye 400 at 20.
- **Small** (400, 14): cost note, trip note, "Questions? Text Eli."; day "Optional" at 12.

Cost figures use tabular numerals.

## Name gate and envelope
The name screen sits on the same blurred painting and scrim, with the prompt in Rye at 30 and the regular input and white pill. The envelope art (`images/envelope/`) is cut from Eli's envelope painting: the back body, the top flap with the compass seal, the flap's inside, and a plain front made from the same paper. Names and the back title are set in Rye in dark ink (rgba(66, 36, 13, 0.9)). Sequence: front with the name, a 1s flip to the back, the flap lifts, the hero's first frame slides out like a letter (`envelope-pocket.webp` holds it in), then grows to exactly where the hero draws that frame and hands off to the page. Reduced motion swaps the faces with no flip. A tap on the envelope skips to the page. Returning visitors get a "Replay envelope" pill (envelope icon, translucent dark, top right of the column), shown only while scrolled to the very top; it replays the envelope with their saved name.

## Layout
A single 430 column centered at every width, designed at 390. Sections are padded 40 top and bottom and 20 at the sides, separated by a full-width hairline. Panels are padded 20 and stack 14–16 apart. The form stacks its groups 26 apart. The page keeps 96 of bottom padding so the sticky Vote pill never hides the last line. Itinerary rows are a two-column grid: a 64 day column, then the plan.

## Elevation & Depth
Mostly flat, with depth from tonal layering: translucent panels over the blurred painting. Shadows are reserved for things that sit above the page.

**Shadow Vocabulary**
- `0 1px 4px rgba(0, 0, 0, 0.25)`: the selected segment in a segmented control.
- `0 6px 20px rgba(0, 0, 0, 0.35)`: the sticky Vote pill.

## Shapes
Soft and rounded throughout: panels 20, inputs and grouped lists 14, segmented tracks 12 with 9 segments, checkbox indicators 7, chips and primary buttons fully pill-shaped. Borders are 1 hairlines; nothing uses a thick or one-sided border.

## Components
- **Primary pill (Submit, sticky Vote):** the one action style. Envelope Paper fill, Paper Ink text, Rye 20, 54 tall (52 in the sticky bar), full width, fully rounded. Pressed: scale 0.985. Disabled: 60% opacity.
- **City chips:** 44 tall pills in a 3-column grid with a strong hairline border; selected fills Envelope Paper with Paper Ink text.
- **Segmented control (month):** a 12-radius track at 10% white with 3 padding; the selected segment fills Envelope Paper with a small shadow.
- **Panels:** Panel Smoke, a hairline border, 20 radius, 20 padding. Trip panels hold the icon (72), name and subtitle, then hairline-divided day rows. Cost panels hold a trip-colored dot before the name, line items with right-aligned tabular figures, and a bold total in the trip color above a strong hairline.
- **Grouped option list (trip, weekends):** iOS inset-grouped rows inside one panel, 54 tall, hairline-separated. Each row has an optional 36 icon, the label and a right-side indicator (circle for one choice, rounded square for many) that fills Envelope Paper with a Paper Ink check when selected. Keyboard focus draws a 2 Invite White ring around the row.
- **Text input:** 50 tall, Panel Smoke, 14 radius, 17 text, muted placeholder; focus turns the border Invite White.
- **Sticky Vote bar:** fixed to the bottom over a fade to the ground; slides in after the title scrolls away and hides while the vote section is on screen.
- **Hero scroll (signature):** a full-screen sticky canvas that steps through the frames with crossfades, then pulls back to the whole painting, ending top-aligned with the title directly underneath. The canvas is transparent, so the blurred painting shows around the frame.

## Do's and Don'ts
### Do:
- **Do** keep the blurred painting and scrim (66% to 86%) behind every section.
- **Do** use Envelope Paper pills (#F0B868 with Paper Ink #2E1A0A) for every action and selected control, and only for those.
- **Do** mark trip ownership with Bourbon Amber (#E8A057) and Lake Blue (#86BFD3) on labels, dots and totals only.
- **Do** put new lists and choices in Panel Smoke panels with hairline rows, 14–20 radius.
- **Do** keep touch targets at least 44 tall.

### Don't:
- **Don't** use cream, light or flat backgrounds.
- **Don't** add party decoration (confetti, neon, emoji icons) or versus framing.
- **Don't** fill buttons or panels with a trip color.
- **Don't** add thick or one-sided accent borders to rounded panels.
- **Don't** drop muted text below 68% white or lighten the scrim.
