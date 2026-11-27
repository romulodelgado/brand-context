---
# The block between the two lines of dashes holds the values a tool can read directly.
# Replace every value. Keep the names on the left as they are.
# Lines that start with # are notes for you. Delete them when you finish.
version: alpha
name: Your brand name
description: One sentence. Who the brand is and what this file covers.
colors:
  # "primary" is required by the format. Use your main text or brand color.
  primary: "#000000"
  # Add your colors below. Name them by what they are, not by where they go.
  background: "#ffffff"
  text: "#000000"
  accent: "#000000"
typography:
  # One entry per text style you use. Three is enough to start.
  title:
    fontFamily: Your title font
    fontSize: 4rem
    fontWeight: 700
    lineHeight: 1.1
  body:
    fontFamily: Your body font
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.5
rounded:
  # Corner radius. Use 0px if your corners are square.
  md: 8px
spacing:
  # Your spacing steps, small to large.
  s1: 0.5rem
  s2: 1rem
  s3: 2rem
components:
  # Optional. A component points to the values above with {curly.braces}.
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
---

# Your brand name: brand guidelines

How to read this file: the block at the top holds the values. Everything below explains when and how to use them. If the two disagree, the values in the block win.

## Overview

Who the brand is, in two sentences. Then the short line you use everywhere, word for word.

List the principles behind the look, three at most, each with one sentence that says what it means in practice.

## Colors

Where the palette comes from. Then the rules: which color is the background, which is text, which is the accent, and what each one must never be used for.

## Typography

Which font does which job. Alignment, capitals, line length, and what to use when the fonts cannot load.

## Layout

Margins by format, in pixels. Where the logo or the name sits. The order of the elements from top to bottom. The sizes of the formats you use.

## Elevation & Depth

Shadows, gradients and glows: allowed or not, and where.

## Shapes

Corner radius, button shape, icon style.

## Voice & Content Strategy

The voice in four words. Then a short list of do's and don'ts for writing. The terms the brand uses and the ones it avoids. Which language to use in each channel.

## Components

One line for each piece you make often: a card, a carousel, a cover, a slide. Say what it always contains.

## Do's and Don'ts

The rules a model is most likely to break. End with this one: "If a fact you need is not listed, ask for it. Do not fill the gap."

## Facts the brand can state

Only the facts that are already published, worded the way you want them repeated. A model must not invent a number or improve one.

## Files

Links to your fonts, your logo or portrait, and your colors as CSS if you have them.
