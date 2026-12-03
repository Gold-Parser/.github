# GOLD Parsing System Community & Fan Organization

Welcome to the **GOLD Parser Community Organization** on GitHub! This space is dedicated to enthusiasts, compiler developers, and language designers who use and appreciate the [GOLD Parsing System](http://goldparser.org) created by Devin Cook.

## About GOLD Parser

**GOLD** is a free, multi-programming language parsing system that uses Deterministic Finite Automata (**DFA**) for lexical analysis and **LALR** state machines for syntax analysis. 

Unlike traditional parser generators (such as Lex/Yacc or ANTLR), GOLD completely separates the grammar definition from the source code. You design and compile your grammar once into an Enhanced Grammar Table (`.egt`) file, and then execute it using lightweight runtime engines across dozens of programming languages.

### Why We Love GOLD
* **True Language Independence:** Write a single `.grm` file and parse it in C#, C++, Java, Python, Delphi, Rust, JavaScript, and more.
* **Clean Grammar Files:** Zero embedded target-language code inside your BNF rules, keeping your language specifications pure and maintainable.
* **Interactive Builder:** Test your grammar, visualize DFA/LALR state tables, and debug shift-reduce or reduce-reduce conflicts in real time using the GOLD Parser Builder.

## What You Will Find Here

This organization serves as a central hub to preserve, modernize, and share GOLD Parser resources:

* **Community Engines:** Maintained and updated runtime engines for modern versions of C#, Python, TypeScript, Go, and C++.
* **Grammar Library:** A curated collection of ready-to-use `.grm` files for popular programming languages, data formats (JSON, XML, SQL), and custom DSLs.
* **Cross-Platform Tools:** CLI utilities, syntax highlighters (VS Code, Vim), and alternatives for running `.egt` files on Linux and macOS.
* **Tutorials & Templates:** Step-by-step guides on building Abstract Syntax Trees (ASTs), error recovery strategies, and custom interpreters.

## Quick Start

1. **Design your grammar:** Open the **GOLD Parser Builder** and define your terminals and rules in a `.grm` file.
2. **Compile to EGT:** Export your compiled tables into an Enhanced Grammar Table (`.egt`) file.
3. **Pick an Engine:** Clone one of our runtime engine repositories for your target language.
4. **Parse:** Load the `.egt` file into the engine and feed it your input stream to generate reductions.

## Contributing

Whether you have written a new engine, modernized an old one, or created a useful `.grm` file, we welcome your contributions!

* **Share a Grammar:** Open a Pull Request in our `grammars` repository.
* **Maintain an Engine:** Reach out via Discussions if you want to transfer or co-maintain a runtime engine repository.
* **Report Issues:** Help us document quirks, edge cases, and workarounds for modern operating systems.

## Disclaimer

This is an **unofficial fan and community-driven organization**. We are not formally affiliated with Devin Cook, though we owe a huge debt of gratitude to his work on the GOLD Parsing System. For original binaries and official documentation, please visit [goldparser.org](http://goldparser.org).
