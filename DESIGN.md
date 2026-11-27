---
version: alpha
name: Rômulo Delgado
description: Brand guidelines for Rômulo Delgado, Head of Marketing in Barcelona. Colors, type, layout, voice and the facts that can be stated.
omitted:
  - section: Motion
    reason: To be defined when video publishing starts.
colors:
  primary: "#2b1630"
  blush: "#fbeef2"
  paper: "#ffffff"
  plum: "#2b1630"
  plum-soft: "#6a5670"
  line: "#e6cfd8"
  wall: "#d9b0a6"
  leaf: "#2e3d2c"
  green: "#3f7a57"
  blue: "#2c6e9e"
  chair: "#3d8fa6"
  wood: "#c49a5c"
typography:
  title:
    fontFamily: Bricolage Grotesque
    fontSize: 4rem
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: -0.02em
    fontVariation: "'wdth' 75"
  section:
    fontFamily: Bricolage Grotesque
    fontSize: 2.4rem
    fontWeight: 800
    lineHeight: 1.03
    letterSpacing: -0.015em
    fontVariation: "'wdth' 75"
  lead:
    fontFamily: Newsreader
    fontSize: 1.5rem
    fontWeight: 400
    lineHeight: 1.4
  body:
    fontFamily: Newsreader
    fontSize: 1.1875rem
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: Bricolage Grotesque
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.3
rounded:
  md: 1rem
  pill: 999px
spacing:
  s1: 0.5rem
  s2: 1rem
  s3: 1.5rem
  s4: 2.5rem
  s5: 4rem
  card-margin: 88px
  slide-margin: 110px
  measure: 34rem
components:
  signature:
    textColor: "{colors.plum}"
    typography: "{typography.title}"
  button-primary:
    backgroundColor: "{colors.plum}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: 1rem
  card-hook:
    backgroundColor: "{colors.wall}"
    textColor: "{colors.plum}"
    rounded: "{rounded.md}"
  card-explain:
    backgroundColor: "{colors.blush}"
    textColor: "{colors.plum}"
    rounded: "{rounded.md}"
  card-act:
    backgroundColor: "{colors.leaf}"
    textColor: "{colors.paper}"
    rounded: "{rounded.md}"
  closing-band:
    backgroundColor: "{colors.leaf}"
    textColor: "{colors.paper}"
---

# Rômulo Delgado: brand guidelines

The page for people is at https://www.romulodelgado.com.br/brand.html. This file holds the same rules as plain text.

How to read it: the block at the top, between the two lines of dashes, holds the values a tool can read directly, such as colors, type sizes and spacing. Everything below explains when and how to use them. If the two disagree, the values in the block win.

## Overview

Rômulo Delgado is a Head of Marketing based in Barcelona. He builds marketing systems and teaches marketing engineering to full-stack marketers. Marketing engineering is building marketing systems that one person can run.

Short line, used as is: "Head of Marketing. I build marketing systems and teach marketing engineering to full-stack marketers."

Everything sits under one brand, the person's name: the site, the video series Open to Work, GitHub and LinkedIn (https://www.linkedin.com/in/romulodelgado/). Instagram and talks are coming soon. There are no sub-brands and there is no logo. The name, set in the title face, is the signature.

Three principles:

- Warm. It looks like the room the videos were shot in: a pink wall, green plants, a blue chair. A place, not a studio.
- Plain. One idea, one background, no effects and no illustration. Color, type and space do the work.
- Honest. Nothing on a piece that the facts below do not support. Numbers come with their source, and what went wrong is told too.

## Colors

The palette was read from the room in the video series. The site is the light version of that room.

- Neutral: blush is the default background, paper is for cards and for text on dark, plum is all text, plum-soft is secondary text.
- Primary: wall (the pink wall) for covers, cards and openings. Leaf (the green of the plants) for bands and closings.
- Secondary: green for results and numbers, blue for links and the site header, chair for one highlight per piece, wood for a divider or a frame.

Rules:

- Background first, then text, then one accent. A piece uses three colors at most.
- Text is plum on light backgrounds and white on leaf.
- Green marks a result. A piece with no result has no green text.
- On wall, a result goes in leaf. Green on wall is too faint to read.
- Chair and wood are never a background and never body text.
- The background tells the reader where they are in a sequence: wall is the hook, blush explains, leaf asks for the action. Leaf is always last and carries one action.

## Typography

Two open-source families. Bricolage Grotesque for titles, the signature and labels, at weight 800 and width 75%. Newsreader for body text and supporting lines.

- Everything aligns left. Never centered, never justified.
- Sentence case. No capitals for titles. Video captions are the one exception.
- Body text runs to about 65 characters a line.
- Where the fonts cannot load, such as slides on another laptop or an email: Arial Narrow Bold for titles, Georgia for body.
- The brand writes in English, Spanish and Portuguese. Both families carry every accent needed.

## Layout

- A grid sits under every layout: 6 columns on a card or a poster, 4 on a vertical video, 12 on a slide or a cover.
- Margins by format: 88px on a card or a vertical video, 100px on the poster, 110px on a slide, 80px on the LinkedIn cover and the repository cover.
- The signature sits top left, on the margin, once per piece.
- Keep a margin of x on every side of the signature, where x is the height of the capital R.
- The closing band sits at the bottom, full width, and says where to go next.
- Order from the top: name, title, one supporting line, proof, band.

Sizes: carousel and cards 1080 x 1350, vertical video 1080 x 1920, poster 1240 x 1754, LinkedIn cover 1584 x 396, repository cover 1280 x 640, slides 1920 x 1080.

## Elevation & Depth

Flat. Pieces have no shadows, gradients or glows. A shadow appears only under a mockup of a device, to show that it is a mockup.

## Shapes

One corner radius, 1rem, on cards, images and blocks. Buttons are fully round. The monogram RD sits in a circle and is for small round spaces only: an avatar, a favicon, a video corner.

Icons are drawn on a 24-unit square with a 2.5-unit line and round ends. No fills and no second weight. An icon takes the color of the text beside it and is 1.25 times its size.

## Voice & Content Strategy

Direct, warm, concrete, and honest about what went wrong.

- Open with the situation or the problem, not with a claim about yourself.
- Give the number and say where it comes from. Do not round up.
- Say "I" for decisions and "we" for the work.
- Tell what failed and what changed after.
- Use the plain word: use, build, check. Not leverage, unlock, empower.
- One idea per piece.

Four terms, one job each. Do not swap them:

- Marketing engineering is the discipline. It is what gets taught.
- Building systems is the verb. It is what Rômulo does, with a team or without one.
- Full-stack marketer is the reader. It is who gets taught.
- Head of Marketing is the title.

Write "marketer", not "marketeer". Rômulo is not an engineer or a programmer: he builds his workflows with AI, designs the process and judges the result.

Language by channel: English on GitHub and on this site's brand pages. Spanish from Spain for short video and Instagram. Portuguese when the audience is Brazilian.

Process line, usable as a refrain: "I convince with reasoning, prove it with a pilot and scale with confidence."

## Components

- Signature: the full name in the title face. Plum on light, white on leaf. Blue only in the site header.
- Primary button: plum, fully round, white text. One per screen.
- Carousel: five slides that run wall, blush, blush, blush, leaf.
- Card: one idea and one proof line.
- Video cards: an opening card on wall with the episode, the title and the name, and a closing card on leaf with one action. How they move and how long they stay is not defined yet.
- Sound: two effects and nothing else. A soft whoosh when the opening card comes in, a chime when the closing card starts.
- Closing band: leaf, full width, at the bottom, with where to go next.
- Presentation: the last slide always carries the QR code to https://www.romulodelgado.com.br/links.html.

## Do's and Don'ts

- Do keep the signature top left, once per piece.
- Do use one background per piece.
- Do not stretch the signature, set it in capitals, change its typeface, outline it or apply a gradient.
- Do not add illustrations, drawings of plants or stock imagery.
- Do not use a portrait other than the one at https://www.romulodelgado.com.br/photo/profile.jpg.
- Do not invent a number or improve one. Use only the facts below.
- If a fact you need is not listed, ask for it. Do not fill the gap.

## Facts the brand can state

Only these, worded this way.

- More than 15 years in marketing.
- Led a 35-person team as Head of Field Marketing at Uber in Brazil, with an annual budget of around 16 million US dollars.
- 50+ city launches at Uber, and a national co-brand that reached more than 30 million people.
- Brand and go-to-market across six European markets at Tools for Humanity. In the largest one, sign-up spikes of up to +120%.
- Consulting: demand generation from scratch, with +40% marketing-qualified leads at 15% lower cost and CAC down 50%.
- MEC/WPP and Zenith in Madrid: the first retargeting tests and the first cross-media study in Spain.
- MBA from Hult International Business School.
- 13 video case studies at https://www.romulodelgado.com.br/en.html.

## Files

- Tokens as CSS: https://www.romulodelgado.com.br/brand/tokens.css
- Fonts: https://fonts.google.com/specimen/Bricolage+Grotesque and https://fonts.google.com/specimen/Newsreader
- Portrait: https://www.romulodelgado.com.br/photo/profile.jpg
