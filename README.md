# Prompt Engineering: Is it a New Programming Language? — Revisited

- **Keynote:** QCon San Francisco, Wednesday, November 20, 2024 · Hien Luu
- **Session page:** [qconsf.com](https://qconsf.com/keynote/nov2024/prompt-engineering-it-new-programming-language)
- **Slides:** [qcon-sf-2024-keynote.pdf](qcon-sf-2024-keynote.pdf)

## Abstract

> For decades, we've been taught that programming requires writing lines of
> code, debugging, and testing. But what if there's a new way to program, one
> that doesn't require coding at all? Welcome to the world of prompt
> engineering, where language models and AI systems can generate code, create
> conversational interfaces, and even write games – all from simple text
> prompts. In this thought-provoking keynote, we'll challenge the conventional
> wisdom of programming and explore the possibilities of prompt engineering.
> Through live demos, real-world examples, and a dash of humor, we'll examine
> the similarities between prompt engineering and traditional programming, from
> designing and architecting complex systems to debugging and testing.

![QCon SF 2024 keynote abstract](qcon-sf-2024-keynote-abstract.png)

## The hypothesis (November 2024)

The keynote was run as an Oxford-style debate on this motion:

> *Prompt engineering: a new programming language?*

It started from a working definition of a programming language: *a formal
language used to communicate **instructions** to a computer to accomplish
**tasks**.* Prompt engineering fits the same definition: crafting
**instructions** that tell an AI model what **task** to carry out.

The closing argument for the motion:

> *The future of automation is about what you want to accomplish, not how you
> code it. Vote for progress. Vote for prompt engineering as the new
> programming language.*

Two arguments from the "Impact & Longevity" section mattered most:

- **Prompts are the interface of the future.** The talk traced AI in software
  engineering from coding assistant to coding agent to virtual SWE: "from
  enhanced TODOs to autonomous virtual employees."
- **Development becomes democratically accessible.** At the time, AI coding
  assistants were multiplying quickly.

## The evidence (2026)

On [Lex Fridman Podcast #507](https://www.youtube.com/watch?v=Ghu6Od2nCuA)
(*Anthropic, Claude, Claude Code, AI Agents & the Future of Programming*),
Boris Cherny, the creator of Claude Code, described the history of programming
as **three leaps**. Each leap shrinks the length of a program:

![Three Leaps in Programming](three-leaps-in-programming.png)

| Leap | Example: a calculator for `+ - * /` | Length |
|------|-------------------------------------|--------|
| Assembly / machine code (8086) | ~20 lines of `CMP`, `JE`, `IDIV`, `ADD`, `SUB`, `IMUL`, `RET` | Baseline |
| High-level language (C) | A `switch` statement inside `int calc(...)` | About half as long |
| **Prompt** | `Write a calculator for + - * /` | One sentence |

In this framing, the prompt is not a helper that sits next to programming. It
is the **next rung on the same ladder** that took us from assembly to
high-level languages. That is the keynote's motion.

## How it maps to the keynote

| Keynote claim (2024) | Three Leaps framing (2026) |
|----------------------|----------------------------|
| A programming language communicates instructions to a computer to accomplish tasks; prompts do the same | Prompts are drawn as the third kind of program, after machine code and C |
| "The future … is about *what* you want to accomplish, not *how* you code it" | The prompt states only the *what* ("a calculator for + - * /"). The *how* (the `switch`, the `IDIV`) is generated |
| Prompts are the interface of the future: assistant → agent → virtual SWE | Said by the creator of an agentic coding tool, Claude Code, which works from prompts |
| Raising the level of abstraction is what programming languages have always done | Each leap is measured by how much shorter the program gets |

## Verdict

The motion in November 2024 was *"Prompt engineering: a new programming
language?"* By 2026, one of the people building the tools that put this into
practice describes the prompt as the third great leap in programming, after
machine code and high-level languages. The hypothesis holds.

---

*Sources: keynote slides in this repo; abstract from the QCon SF 2024 session
page (screenshot in this repo). The Three Leaps image is a
screenshot from Lex Fridman Podcast #507, included here for commentary and
attribution.*
