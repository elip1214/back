# Build brief: Eli's bachelor party voting site

## Goal
A one-page website I'll send to about 12 friends in a group text. They compare two trip options, check what each costs from their city, and vote. Votes go to a Google Form. Host it on GitHub Pages.

## Ground rules
- Phone only. Design for a 390px-wide screen. It just has to not break on desktop: center a 430px column.
- Use the copy below word for word. Don't add taglines, intros or extra text.
- One static `index.html` with inline CSS and JS. No framework, no build step.
- Put the images in an `images/` folder. I'll add these files:
  - `frames/frame-01.jpg` to `frames/frame-25.jpg`: stills for the opening scroll animation
  - `preview.jpg`: the link preview image (1200×630)
  - `hero.png`: the full group image (not used on the page; kept for reference)
  - `barrel.png`: bourbon barrel and bottle icon, transparent background
  - `mountain.png`: mountain and trail icon, transparent background
- Ask me before changing anything about the design or content.

## Look
- Background: #16130F (very dark brown). Cards: #221D17. Dividers: #3A3128. Input borders: #4A4036.
- Text: #F4EFE7. Secondary text: #D9D1C5. Muted text: #B9AFA2.
- Bourbon Trail color: #E29A4C (amber). Mountains color: #7DB5C9 (lake blue). Use these consistently for each trip's headings, labels and totals.
- No cream or light backgrounds.
- Fonts (Google Fonts): Rye for headings, Inter for everything else. Body 16px, line height 1.5.
- Cards: 14px corner radius, 18px padding. Trip cards have a 4px top border in the trip's color.
- Buttons and inputs: 10px radius, at least 44–48px tall.
- Section padding: 28px top and bottom, 20px sides, with a 1px divider between sections.

## Sections, in order

### 1. Hero (scroll animation)
- `images/frames/` holds 25 stills from a short video: `frame-01.jpg` (a close-up of a map) through `frame-25.jpg` (the full group at the signpost). The first and last are sharper, at 788×1402; the rest are 720×1280. All have the same shape, so scale them to the same display size.
- Open on `frame-01.jpg`, filling the screen. As the person scrolls, step through the frames in order, so the scroll plays the video: the camera pulls back from the map to reveal me, then the group and the signpost. Scrolling back up plays it in reverse.
- How: a section about 300vh tall with a sticky, full-screen frame inside it. Map scroll progress through the section (0–1) to a frame number, and swap the image (or draw it on a canvas). Preload all 25 frames on page load so there's no flicker.
- When the last frame is reached, the page scrolls on normally into the title below.
- A small "Scroll" hint at the bottom of the first frame, which fades out once scrolling starts.
- If the person has reduced motion turned on, skip the animation and show `frame-25.jpg` as a still image.
- `hero.png` is not used on the page.
- H1 (Rye, 34px): **Eli's Bachelor Party**
- Under it (17px): "Two options for the bachelor party, help me choose."
- Small muted line: "Vote at the end."

### 2. The two trips
- H2: "The two trips"
- Intro line: "June weekends run Thursday to Sunday. Thursday is optional: come early for a longer trip, or arrive Friday, when most activities start. July 4th weekend runs Friday to Monday."
- Two cards, each with the icon (72px wide) next to the trip name and a subtitle, then a day-by-day list: day name in the trip color on the left, the plan on the right. Under "Thu", add a small muted "Optional".

**Bourbon Trail** (`barrel.png`), subtitle "Kentucky · Thu–Sun"
- Thu (Optional): Fly in early. Golf or Churchill Downs, dinner in Louisville.
- Fri: Everyone arrives. Downtown distillery, night out in Louisville.
- Sat: Full-day van tour of 3–4 distilleries.
- Sun: Brunch, fly home.

**Mountains** (`mountain.png`), subtitle "2–3 hrs from Boston · Thu–Sun"
- Thu (Optional): Drive up early. Settle in, grill at the house.
- Fri: Everyone arrives. Hike or lake.
- Sat: Lake or golf. Big dinner at the house.
- Sun: Breakfast, drive home.
- Muted note: "Location TBD. Possibly free lodging."

### 3. What it costs you
- H2: "What it costs you"
- Muted line: "Where are you coming from?"
- City buttons in a 3-column grid: Boston, NYC, LA, Chicago, Montreal. Boston is selected by default.
- Below, two buttons: June / July 4th. June is selected by default.
- Selected button: #F4EFE7 background with dark text. Unselected: transparent with a #4A4036 border.
- Two cost cards (Bourbon Trail, then Mountains). Each shows line items with amounts on the right, then a bold total in the trip color. Totals add up the low and high ends.
- Footer note: "Estimates per person, including Thursday. Low end is basic economy and a quiet weekend; high end is main economy and nights out."

**Bourbon Trail line items**
- Flights: from the table below
- Lodging, up to 3 nights: $250–350
- Distillery tour + van: $300–400
- Food and drinks: $300–450

| City | June flights | July 4th flights |
| --- | --- | --- |
| Boston | $490–590 | $590–710 |
| NYC | $360–460 | $430–550 |
| LA | $380–480 | $455–575 |
| Chicago | $390–490 | $470–590 |
| Montreal | $450–550 | $540–660 |

**Mountains line items**
- Flight to Boston: only for NYC, LA and Chicago (from the table below). Boston and Montreal drive, so leave this row out for them.
- Lodging, up to 3 nights: $0–300
- Gas: "Gas, shared car" $30–60. For Montreal, "Gas, drive from Montreal" $60–100.
- Food and drinks: $300–450

| City | June flight | July 4th flight |
| --- | --- | --- |
| NYC | $400 | $480 |
| LA | $600 | $720 |
| Chicago | $400 | $480 |

Format amounts as "$1,340–1,790". Show a single number when low and high are the same.

### 4. Vote
- H2: "Vote"
- Your name: text input, placeholder "First and last"
- "Which trip?": full-width radio rows. Each row has a small icon (~36px) before the label:
  - Bourbon Trail (barrel icon, label in amber)
  - Mountains (mountain icon, label in blue)
  - Either works (both icons at half size, side by side)
- "Which weekends work?" with "Pick all that apply" in muted text. Checkbox rows:
  - June 3–6 (Thu–Sun)
  - June 10–13 (Thu–Sun)
  - July 2–5 (Fri–Mon)
- "Does the Bourbon Trail cost work for you?": Yes / No, side by side.
- Submit button: full width, amber background, dark text.
- Under it, muted and centered: "Questions? Text Eli."
- Radios and checkboxes use `accent-color: #E29A4C`.

## Sending votes to the Google Form
The form is already made and published. Use these values exactly:

- Submit URL: `https://docs.google.com/forms/d/e/1FAIpQLSckJ8D0ZzuCB4RW2yfKw7o1Jr296VAazHaX3oBnb7pu4sYJjg/formResponse`
- Name: `entry.845448267`
- Which trip?: `entry.605720229`. Values: `Bourbon Trail`, `Mountains`, `Either works`
- Which weekends work?: `entry.1748126855`. Values: `June 3–6 (Thu–Sun)`, `June 10–13 (Thu–Sun)`, `July 2–5 (Fri–Mon)`. Send one `entry.1748126855` field per checked box.
- Does the Bourbon Trail cost work for you?: `entry.948656647`. Values: `Yes`, `No`
- The values use en dashes (–), not hyphens. They must match exactly or Google drops the answer.

- On submit: require a name and a trip choice. Then POST to the form with `fetch(..., { mode: 'no-cors' })` and show a thank-you message in place of the form: "Thanks, got your vote."
- Answer values must match the Google Form options exactly.

## Deploy
- This repo is already set up, and the images are in `images/`. Put the site in `index.html` at the repo root.
- Push your work and open a pull request. I'll merge it and turn on GitHub Pages myself.
- Add Open Graph tags (title "Eli's Bachelor Party", description "Two options for the bachelor party, help me choose.") so the link previews nicely in the group text. For the image, ask me for the site's GitHub Pages address and use the full URL of `images/preview.jpg`, with `og:image:width` 1200 and `og:image:height` 630.
