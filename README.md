# Aptitude and Logic Vault (Version 5)

A **first-principles, visual-first, folder-per-topic knowledge base** covering Mental Math, Number Systems, Quantitative Aptitude, Data Interpretation, Deductive Logic, and Timed Exam Playbooks. Built in pure Markdown with zero HTML dependencies so every folder renders immediately on GitHub, Obsidian, VS Code, and mobile apps.

```text
+===========================================================================+
|                      APTITUDE AND LOGIC VAULT  v5                         |
|     Pure Markdown  |  ASCII Visual Diagrams  |  Proof-to-Shortcut         |
+===========================================================================+
|                                                                           |
|   [01] Mental Math         -->  Speed arithmetic, roots, verification     |
|   [02] Number System       -->  Divisibility, cyclicity, mod, factors     |
|   [03] Quant Aptitude      -->  Ratios, CI/SI, mixtures, work, TSD, PnC   |
|   [04] Deductive Logic     -->  Venn diagrams, seating, trees, puzzles    |
|   [05] Data Interpretation -->  Fast chart reading, ratio shortcuts       |
|   [06] Cheat Sheets        -->  Printable squares, cubes, fractions       |
|   [07] Study Roadmaps      -->  7-day sprint, 30-day plan, tracker        |
|   [08] Diagnostics         -->  Timed drills & mistake-log framework      |
|                                                                           |
+===========================================================================+
```

## Quick Navigation Interface

| Section | Core Focus | Start Here |
| :--- | :--- | :--- |
| **[01 - Mental Math](./01-mental-math/README.md)** | Base arithmetic, crosswise multiplication, squaring, roots, digit-sum | [Base & Complement](./01-mental-math/base-and-complement/README.md) |
| **[02 - Number System](./02-number-system/README.md)** | Divisibility, HCF/LCM, cyclicity, negative remainders, trailing zeros | [Unit Digit Cyclicity](./02-number-system/unit-digit-and-cyclicity/README.md) |
| **[03 - Quantitative Aptitude](./03-quantitative-aptitude/README.md)** | Percentages, ratios, profit/loss, interest, mixtures, work, TSD, PnC | [Percentages & Ratios](./03-quantitative-aptitude/percentages-and-ratios/README.md) |
| **[04 - Deductive Logic](./04-deductive-logic/README.md)** | Syllogisms, seating, blood relations, coding-decoding, directions, puzzles | [Syllogisms](./04-deductive-logic/syllogisms/README.md) |
| **[05 - Data Interpretation](./05-data-interpretation/README.md)** | Percentage-change shortcuts, ratio comparison, table/chart triage | [DI Speed Strategies](./05-data-interpretation/di-speed-strategies/README.md) |
| **[06 - Cheat Sheets](./06-cheat-sheets/README.md)** | Rapid revision tables for squares, cubes, fractions, and algebra | [Fraction to Percent](./06-cheat-sheets/fraction-to-percent-table/README.md) |
| **[07 - Study Roadmaps](./07-study-roadmaps/README.md)** | Guided 7-day sprint, 30-day mastery plan, and progress tracker | [7-Day Speed Sprint](./07-study-roadmaps/7-day-speed-sprint/README.md) |
| **[08 - Diagnostics](./08-diagnostics/README.md)** | Mixed timed drills and a structured error-analysis log | [Error Log Framework](./08-diagnostics/error-log-framework/README.md) |

## Concept Dependency Map

```text
                 [06] Cheat Sheets (Squares, Cubes, Fractions)
                                       |
               +-----------------------+-----------------------+
               v                                               v
      [01] Mental Math                                [02] Number System
   (Base, Crosswise, Roots)                      (Divisibility, Mod, Cyclicity)
               |                                               |
               +-----------------------+-----------------------+
                                       v
                          [03] Quantitative Aptitude
                     (Ratios, TSD, Work, CI/SI, Mixtures)
                                       |
               +-----------------------+-----------------------+
               v                                               v
     [04] Deductive Logic                            [05] Data Interpretation
  (Syllogisms, Grids, Puzzles)                    (Charts, Tables, Ratios)
               |                                               |
               +-----------------------+-----------------------+
                                       v
                         [07] Roadmaps & [08] Diagnostics
                    (7-Day Sprint, Drills, Error Log)
```

## Mental Math Decision Tree

```text
What are you computing?
  |
  +-- Multiplication (a x b)
  |     |-- Both near 10, 100, or 1000?   --> 01/base-and-complement
  |     +-- General 2-digit or 3-digit?   --> 01/crosswise-multiplication
  |
  +-- Squaring (n^2)
  |     |-- Ends in 5?                    --> 01/sub-base-squaring (k5 rule)
  |     |-- Between 30 and 70?            --> 01/sub-base-squaring (Base 50)
  |     +-- Between 75 and 125?           --> 01/sub-base-squaring (Base 100)
  |
  +-- Roots
  |     |-- Perfect cube (up to 6 digits) --> 01/cube-roots-and-square-roots
  |     +-- Perfect square                --> 01/cube-roots-and-square-roots
  |
  +-- Verification
  |     +-- Need a 5-second sanity check? --> 01/digit-sum-checking
  |
  +-- Repeating decimals
        +-- Convert 0.2727... to fraction --> 01/recurring-decimals
```

## Author & Mission

Curated and maintained by **Ruppa Rishendra** ([Ikshvaku Vidya Academy](https://ikshvakued.blogspot.com)).

The goal of this repository is simple: replace rote shortcut memorization with **visual intuition, algebraic proof, and structured practice** so every learner can think faster and make fewer mistakes under exam pressure.
