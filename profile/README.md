# Lyric — An Evolving Programming Language

Lyric is a memory-safe systems programming language for humans and AI agents to write together. Its compiler is written in Lyric and generates C.

**[Try Lyric](https://lyriclang.org/)** · [Explore the compiler](https://github.com/waywardgeek/lyric) · [Read the construction book](https://github.com/waywardgeek/lyric/blob/main/book/README.md)

## What if we lost the source code?

Could someone rebuild the software from the knowledge we kept?

That's a question we test. We give a fresh AI coding agent a construction book, the prerequisites, and public tests we call *graders*. The agent builds its own implementation without seeing ours. When a reader has to guess why a decision matters, we have something to teach better.

Our bet is that the language, the coding agent, and the model can evolve together. We want each generation to inherit the reasons behind the design, including what we tried that didn't work.

## Start with a library

- **[UTF-8](https://github.com/lyric-lang-org/lyric-utf8)** — Which byte tells you a sequence is invalid? [Build a codec](https://github.com/lyric-lang-org/lyric-utf8/blob/main/book/01-codec.md) that reports the error as soon as it knows.
- **[JSON](https://github.com/lyric-lang-org/lyric-json)** — What if you've found every field you need, but the last byte makes the document invalid? [Build a reader and writer](https://github.com/lyric-lang-org/lyric-json/blob/main/book/01-summary.md) that use the UTF-8 library.

**Don't trust a Lyer. Run the graders.**
