# GOLD Parsing System Community (`Gold-Parser`)

Welcome to the **Gold-Parser** GitHub organization! This community hub is dedicated to preserving, modernizing, and building open-source tools, compilers, and runtime engines around Devin Cook's [GOLD Parsing System](http://goldparser.org).

## About GOLD Parser

**GOLD** is a free, multi-programming language parsing system that uses Deterministic Finite Automata (**DFA**) for lexical analysis and **LALR(1)** state machines for syntax analysis. 

Unlike traditional parser generators (such as Lex/Yacc or ANTLR), GOLD completely separates the grammar definition (`.grm`) from your application code. Grammars compile into self-contained binary tables (`.cgt` or `.egt`) that can be executed across different languages and platforms—or compiled directly on the fly using our standalone Java toolchains without needing the Windows-only GOLD Parser Builder.

## Organization Repositories

We currently maintain two full-featured, modern **Java 21** implementations covering both major versions of the GOLD file format:

| Repository | GOLD Compatibility | Description |
| :--- | :--- | :--- |
| [**jgold-parser**](https://github.com/Gold-Parser/jgold-parser) | **GOLD 5.2** (`.egt` v5.0 & `.cgt` v1.0) | A modular GOLD-style LALR(1) parser generator, CLI, and runtime engine for Java 21. Supports Enhanced Grammar Tables (`.egt`), lexical groups, DFA minimization, `.pgt` & Pebble code generation, `.grm` formatting/linting, and an integrated Language Server (LSP) with VS Code support. |
| [**jgoldie**](https://github.com/Gold-Parser/jgoldie) | **GOLD 3.4** (`.cgt` v1.0) | A complete Java 21 port of Nick Sabalausky's [Goldie](http://semitwist.com) engine. Features a standalone `.grm` grammar compiler (`grmc`), CGT inspection and decompilation (`cgt2grm`), multi-error recovery, rich Rust-style diagnostics, Graphviz DOT export, `.pgt`/Pebble skeleton generation, and an LSP server. |

### Key Highlights Across Our Toolchains
* **No Windows Builder Required:** Both repositories include complete `.grm` meta-language compilers, DFA/LALR table generators, linters, and formatters that run natively on Linux, macOS, and Windows.
* **Classic & Modern Templating:** Full compatibility with legacy GOLD Program Templates (`.pgt`) alongside automatic conversion to modern **Pebble** templates (`.peb`), including a static Java code generator that embeds state machines directly into source code.
* **IDE Integration:** Built-in Language Server Protocol (LSP) implementations and Visual Studio Code extensions providing live diagnostics, FIRST/FOLLOW hover info, go-to-definition, and syntax highlighting for `.grm` files.
* **Decompilation & Inspection:** Tools to inspect binary `.cgt`/`.egt` records, diff compiled tables against official GOLD Builder output, and reconstruct `.grm` grammars from compiled tables.

## Getting Started

1. **Choose your target format:**
   * Use [**jgold-parser**](https://github.com/Gold-Parser/jgold-parser) if you need **GOLD 5.2** (`.egt` v5.0) support and native lexical groups.
   * Use [**jgoldie**](https://github.com/Gold-Parser/jgoldie) if you work with **GOLD 3.4** (`.cgt` v1.0) workflows or want compatibility with the Goldie ecosystem.
   
2. **Build from source:** Both projects use Maven and require **JDK 21+**:
   ```bash
   git clone https://github.com/Gold-Parser/jgold-parser
   cd jgold-parser
   mvn package
   ```
3. **Compile or parse:** Run the generated CLI JAR to compile `.grm` files, lint grammars for LALR conflicts, generate code skeletons, or parse input files directly.

## Contributing

Contributions from compiler enthusiasts and GOLD Parser users are always welcome!
* **Engines & Ports:** Have a GOLD Parser runtime or compiler tool in another language (Rust, Go, C#, Python, TypeScript, etc.)? Reach out to host or link it here.
* **Grammars & Templates:** Feel free to open issues or pull requests with sample `.grm` files, bug reports, or new `.pgt`/`.peb` templates.

## License & Disclaimer

* Both `jgold-parser` and `jgoldie` are licensed under the **LGPL-2.1 license**.
* This is an **unofficial community and fan organization**. We are not formally affiliated with Devin Cook, though our work is built upon and inspired by his original GOLD Parsing System specification.
