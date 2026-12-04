![One brand file, read by people and by AI](assets/cover.png)

# brand-context

Your brand lives in three places that disagree: a PDF a designer made two years ago, whatever is actually on your website, and what each person remembers. Now add a fourth reader that remembers nothing: the AI you ask to write and design for you.

**Is this for you?** If other people (an agency, a freelancer, a colleague) or an AI make things in your name, and you want all of it to look and sound the same, this repository is for you.

**Not sure what "brand guidelines" are?** The written rules of how a brand looks and sounds: its colours, its type, its voice, the facts it is allowed to state. A plain-language explanation: [Canva Design School: what are brand guidelines](https://www.canva.com/learn/brand-guidelines/).

**The idea.** One source of truth, two readers. The same guidelines live in one plain-text file. Published as a page, people read it: your agency, your freelancer, you. Served as a link, agents read it: any AI, before it writes or designs anything. Neither can drift from the other, because they are the same document. This is context engineering applied to one file: the brand.

**What you will find here.** A template to fill in, a filled example for an invented brand, a setup questionnaire that asks which formats you actually need, three prompts to write, use and check the file, a 20-point eval, and the one rule to put in your own "read me first": *anything about brand consistency or asset production goes through the brand guidelines first.*

You do not need to code. If you can fill in a form, you can do this.

---

## What you need

- A website, a deck or any material where your brand already shows. (No website? The questionnaire works from your answers alone.)
- An AI assistant that can read a file or open a link: Claude, ChatGPT or another.
- Twenty minutes for the questionnaire, an hour to correct the first draft.

## Install in 3 steps

1. **Get the files.** Green **Code** button above → **Download ZIP**, unzip. (Fork it if you use GitHub.)
2. **Run the setup questionnaire.** Open [`SETUP-PROMPT.md`](SETUP-PROMPT.md), paste it into your assistant with your website address, and answer its questions. The one that matters most: *which formats do you need?* Slides, invitations, social posts, a newsletter header, a one-pager. It varies by project, so the questionnaire asks instead of guessing, and proposes defaults from what it sees on your site.
3. **Correct the draft.** The assistant writes a first `DESIGN.md` from the template. Fix every line marked **TO CONFIRM**. Then run the eval (prompt 3 below).

## What comes out

- One file, `DESIGN.md`, with a block of values at the top (colours, type, spacing) that tools read directly, and plain text below it (voice, vocabulary, facts, formats) that people and models read.
- A list of your formats, each with its size and its rules, so a request like "make the invitation" has one answer.
- A link. Put the file on your site or in a repository and every request to any AI starts with "read this first".

See a filled example for an invented brand: [`examples/sample-brand.md`](examples/sample-brand.md).

And a real one, published as a page for people: [romulodelgado.com.br/brand.html](https://www.romulodelgado.com.br/brand.html). The same text that an AI reads as a file, laid out for an agency, a freelancer or a colleague to scroll.

![The brand file published as a page](assets/brand-page.png)

## The prompts

**Prompt 1. First draft from what already exists.**

```text
Read my website at [URL] and the template below. Fill in the template for my brand.
Use only what you can see on the site. Where the site does not answer a field,
write "TO CONFIRM" and ask me. Do not invent colours, numbers or facts.

[paste TEMPLATE.md]
```

**Prompt 2. Use the file.**

```text
Before writing or designing anything, read [link to your DESIGN.md] and follow it.
If a fact you need is not in the file, ask me. Do not fill the gap.
```

**Prompt 3. Check the file.**

```text
Run the 20 checks in the eval below against my DESIGN.md. For each one answer
pass or fail, and quote the line that made you decide. Do not fix anything yet.

[paste EVAL.md]
[paste your DESIGN.md]
```

## What is in this repository

| File | What it is |
|---|---|
| [`SETUP-PROMPT.md`](SETUP-PROMPT.md) | The questionnaire. Start here |
| [`TEMPLATE.md`](TEMPLATE.md) | The blank file, one line of help in every field |
| [`examples/sample-brand.md`](examples/sample-brand.md) | A filled example: an invented coffee roaster |
| [`tokens.css`](tokens.css) | The example's colours and type as CSS, for anyone building pages |
| [`EVAL.md`](EVAL.md) | 20 checks to run before you trust the file |

## What went wrong the first time

My own first version passed 8 of 20 checks. Three of the failures:

- A margin rule that was wrong. It said "8% of the short side". That held for cards and posters and failed for slides and covers.
- A colour rule that allowed text nobody could read: green on a pink background.
- Channels listed as if they existed. Two were planned, not live. They now say "coming soon".

A model follows the file to the letter. A mistake in the file becomes a mistake in every piece.

## How it connects

This file is one of the files your AI reads before working. Keeping that folder clean, so the file stays current and is not contradicted by an older draft, is a separate routine: [context-housekeeping](https://github.com/romulodelgado/context-housekeeping).

## Questions

**Which tools can read it?** Any model that can read a file or open a link. The format is [DESIGN.md](https://github.com/google-labs-code/design.md), an open specification published by Google Labs in 2026, still marked alpha.

**Why one file and not a brand book?** A model reads plain text best. The block at the top holds the values a tool can read directly; the text below explains when to use them.

**The format is about design. What about voice and facts?** The format accepts extra sections. Use them for voice, for the terms you want to be known for, and for the list of facts a model is allowed to state.

**Do I need a website?** No. A website makes the first draft faster and gives you a link to share. The file works the same as an attachment.

**Where is your own brand file?** In a private repository, published as a page at [romulodelgado.com.br/brand.html](https://www.romulodelgado.com.br/brand.html). This repository holds the kit, not my brand.

## Who made this

I am Romulo Delgado, a marketer, not a programmer. I wrote the first version for my own brand, failed my own eval, and kept the template, the prompts and the eval here for anyone else. More at [romulodelgado.com.br](https://www.romulodelgado.com.br) · [GitHub profile](https://github.com/romulodelgado).

## License

[MIT](LICENSE). Copy the template, the questionnaire, the prompts and the eval and use them for your own brand.
