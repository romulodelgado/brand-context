![brand-context](assets/cover.png)

# brand-context

One file that tells an AI model how your brand looks and sounds, so you stop explaining it in every prompt.

You write the file once. After that, every request starts with "read this first", and the model works from your colors, your type, your voice and your facts.

You do not need to code. If you can fill in a form, you can do this.

## Start here

1. **Copy the template.** Open [`TEMPLATE.md`](TEMPLATE.md), copy all of it, and save it as `DESIGN.md`.
2. **Fill it in.** Do it by hand, or use prompt 1 below and let a model write the first draft from your website. Then correct the draft yourself.
3. **Check it.** Run the eval in [`EVAL.md`](EVAL.md). The first version of mine passed only 8 of 20 checks.
4. **Use it.** Put the file where your model can read it and start every request with prompt 2.

## What is in this repository

| File | What it is |
|---|---|
| [`TEMPLATE.md`](TEMPLATE.md) | The blank file, with one line of help in every field |
| [`DESIGN.md`](DESIGN.md) | A filled example: my own brand |
| [`tokens.css`](tokens.css) | The same colors and type as CSS, for anyone building pages |
| [`EVAL.md`](EVAL.md) | 20 checks to run before you trust the file |

The example as a page for people: [romulodelgado.com.br/brand.html](https://www.romulodelgado.com.br/brand.html). The same file is served at [romulodelgado.com.br/brand.md](https://www.romulodelgado.com.br/brand.md), so a model can read it from a link.

## The prompts

**Prompt 1. Write the first draft from what already exists.**

```text
Read my website at [URL] and the template below. Fill in the template for my brand.
Use only what you can see on the site. Where the site does not answer a field,
write "TO CONFIRM" and ask me. Do not invent colors, numbers or facts.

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

## What went wrong the first time

My first version passed 8 of 20 checks. Three of the failures:

- A margin rule that was wrong. It said "8% of the short side". That held for cards and posters and failed for slides and covers.
- A color rule that allowed text nobody could read: green on the pink background.
- Channels listed as if they existed. Instagram and talks were planned, not live. They now say "coming soon".

A model follows the file to the letter. A mistake in the file becomes a mistake in every piece.

## Questions

**Which tools can read it?** Any model that can read a file or open a link. The format is [DESIGN.md](https://github.com/google-labs-code/design.md), an open specification published by Google Labs in 2026. It is still marked alpha, so expect small changes.

**Why one file and not a brand book?** A model reads plain text best. The block at the top of the file holds the values a tool can read directly. The text below it explains when to use them.

**What about voice and facts? The format is about design.** The format accepts extra sections. I use them for voice, for the terms I use and for the list of facts a model is allowed to state.

**Do I need a website?** No. A website makes the first draft faster and gives you a link to share. The file works the same as an attachment.

## License

[MIT](LICENSE). Copy the template, the prompts and the eval and use them for your own brand. `DESIGN.md` describes mine: learn from it, and replace every value with yours.

## About

I'm Rômulo Delgado, a Head of Marketing based in Barcelona. I build marketing systems and teach marketing engineering to full-stack marketers. Marketing engineering is building marketing systems that one person can run, with AI doing the heavy lifting and your own judgment deciding what goes out.

[Site](https://www.romulodelgado.com.br) · [LinkedIn](https://www.linkedin.com/in/romulodelgado/) · [All links](https://www.romulodelgado.com.br/links.html)
