---
name: NDMA Studio
description: White poster sheet with one electric-blue instrument for booking a massage.
colors:
  paper: "#ffffff"
  wash: "#f7f8fa"
  tint: "#eef0ff"
  ink: "#0d0d0d"
  muted: "#595959"
  line: "#d9dced"
  blue: "#001aff"
  blue-deep: "#0818a8"
  blue-press: "#0012b8"
  live: "#0e8a43"
typography:
  display:
    fontFamily: "Pangolin, Manrope, sans-serif"
    fontSize: "2.15rem"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "0em"
  headline:
    fontFamily: "Pangolin, Manrope, sans-serif"
    fontSize: "1.7rem"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "0em"
  body:
    fontFamily: "Manrope, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: "0em"
  label:
    fontFamily: "Manrope, Segoe UI, sans-serif"
    fontSize: "0.82rem"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "0em"
rounded:
  control: "14px"
  panel: "20px"
  sheet: "28px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "22px"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "12px 16px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.blue-press}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "12px 16px"
    height: "52px"
  button-choice:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  button-choice-pressed:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  chip:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 14px"
    height: "44px"
  chip-selected:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 14px"
    height: "44px"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "48px"
---

# Design System: NDMA Studio

## Overview

**Creative North Star: "A white poster you can book from."**

The page is a narrow white sheet, the same proportion as a phone, set on the studio's deep blue when there is room around it. The headline is marker lettering. Everything that takes a booking is a plain geometric grotesque. Blue is the stamp: the mark, the active city, the chosen slot, and the commit button. The rest of the sheet stays white and black so the stamp stays rare.

Density is mobile-first. The first screen holds the offer and the four body questions. The schedule appears only after a choice. Depth comes from a wash panel on white paper, not from stacked cards.

**Key Characteristics:**
- White sheet, deep-blue field only outside the sheet
- Marker display, Manrope for every control
- One electric blue for action and selection
- Pills for the commit and the slots, 14px corners for choices and fields
- The circled, struck A is the logo, not a status icon

## Colors

White paper, black ink, one electric blue. A green dot is only the live-booking status.

### Primary
- **Electric stamp** (#001aff): Logo, selected city, selected slot, commit button, text links, focus ring.
- **Stamp press** (#0012b8): Hover and pressed state of the commit button.
- **Poster blue** (#0818a8): The field behind the sheet on wide screens, and the headline ink.

### Neutral
- **Paper** (#ffffff): The sheet.
- **Wash** (#f7f8fa): The booking panel and the city switch track.
- **Tint** (#eef0ff): Pressed choices, the format badge, avatar grounds.
- **Ink** (#0d0d0d): Body and headlines that are not the poster.
- **Quiet** (#595959): Secondary lines, legends, the prototype caption.
- **Hairline** (#d9dced): Borders on choices, fields, and the header.
- **Live** (#0e8a43): The small status dot beside the 24/7 line. Not a button color.

### Named Rules
**The Stamp Rule.** Electric blue marks the thing the thumb should hit next. It does not paint large neutral regions inside the sheet.

## Typography

**Display Font:** Pangolin (with Manrope)
**Body Font:** Manrope (with Segoe UI)

**Character:** Pangolin is the hand-lettered poster. Manrope is the booking instrument. They do not swap jobs.

### Hierarchy
- **Display** (400, 2.15rem, 1.08): The first-screen promise.
- **Headline** (400, 1.7rem, 1.12): The question, the service name, the confirmation, the FAQ title.
- **Body** (400, 1rem, 1.45): The promise under the title and the session description.
- **Label** (700, 0.82rem, 1.35): Field labels, legends, the trust line, chips.

### Named Rules
**The Marker Rule.** Pangolin is for short poster lines. Names, prices, buttons, and form labels stay in Manrope.

## Layout

The page is white at every width. Content stops at 1120px so a wide monitor does not stretch the poster.

- **Phone, under 768px:** one column. The promise, then the four questions, then the accordion. Gutters are 18px.
- **Tablet, 768px and up:** two columns. The poster stays on the left, the booking instrument on the right.
- **Desktop, 1024px and up:** the same split with more air. The four questions sit in a two-by-two grid. Name and messenger sit side by side. The three visit answers are open in a row.

The header is a sticky three-part bar: mark, city switch, record button. Dates scroll sideways when they do not fit; times wrap.

## Elevation & Depth

The sheet is flat. On a wide screen it lifts off the blue field with one neutral shadow. Inside the sheet, layers are tonal: paper, then a wash panel. Selection is a blue fill or a blue border, not a glow.

### Shadow Vocabulary
- **Sheet lift** (`box-shadow: 0 18px 40px rgba(0, 0, 0, 0.22)`): Only the sheet against the blue field. Removed when the sheet is full-bleed.

### Named Rules
**The Flat Sheet Rule.** Shadows do not appear on buttons, cards, or the booking panel.

## Shapes

Controls that commit or select time are pills. Choices and text fields are 14px. The booking panel is 20px. The sheet on a wide screen is 28px. The logo A is a circle with a short stroke through the letter.

## Components

### Buttons
- **Shape:** Pill for the commit and the header record button (999px). 14px for a body-question choice.
- **Primary:** Electric stamp, white Manrope 700, 52px tall, full width of the panel.
- **Hover / Focus:** Press color #0012b8. Focus is a 2px electric outline, 2px outside the control.
- **Choice:** White, hairline border, title in 700 and a quiet subtitle. Pressed state is tint with an electric border.

### Chips
- **Style:** White pill, hairline, 44px tall, Manrope 600.
- **State:** Selected chip is electric with white text. Dates scroll; times wrap and do not stretch.

### Cards / Containers
- **Corner Style:** 20px for the booking and confirmation panel.
- **Background:** Wash on paper.
- **Shadow Strategy:** None. See the Flat Sheet Rule.
- **Border:** None on the panel. Hairlines live on the controls inside it.
- **Internal Padding:** 16px.

### Inputs / Fields
- **Style:** 48px, 14px corners, hairline, paper fill, 16px type so a phone does not zoom.
- **Focus:** Electric border.
- **Error:** Poster-blue border, tint fill, and a sentence that says what to type.

### Navigation
- **Style:** Sticky white bar. The city control is a wash pill; the active city is an electric pill. The record button scrolls to the question.

### Format badge
- **Style:** Tint pill, electric text, 0.75rem Manrope 700.
- **Placement:** After the service name, never above a heading.

## Do's and Don'ts

### Do:
- **Do** keep the phone as one column and give tablet and desktop a two-column page that stops at 1120px.
- **Do** use Pangolin on the poster lines and Manrope on the booking.
- **Do** change price, currency note, and studio address when the city changes.
- **Do** label demo prices, slots, and master names as a prototype.

### Don't:
- **Don't** put a kicker or badge above a heading.
- **Don't** add a second accent color for buttons or errors.
- **Don't** put a colored glow on the sheet.
- **Don't** replace the circled A with a generic check or a cancel symbol.
