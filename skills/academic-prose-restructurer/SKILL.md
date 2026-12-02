---
name: academic-prose-restructurer
description: Restructure and paraphrase academic and technical prose to vary syntactic patterns, clause openings, and sentence cadence while strictly locking domain terminology, mathematical formulas, citations, and numerical data. Use when polishing, revising, or stylistically diversifying research papers, grant proposals, technical reports, or literature reviews.
---

# Academic Prose Restructurer

Restructure scholarly and technical prose to diversify n-gram phrasing, clause openings, and sentence rhythm while preserving 100% of technical precision, domain terminology, and formatting.

## Core Mechanism

Rewriting clause openings and replacing at least 25% of non-anchor connective and generic words breaks repetitive n-gram sequences and uniform phrasing patterns without relying on mechanical synonym substitution.

## Phase 1: Anchor Locking (Strict Invariance)

Before rewriting, identify and freeze the following elements. Never paraphrase, translate, expand, or alter the internal structure of locked anchors:

1. **Domain Terminology & Proper Nouns**: Specialized technical terms, standardized methods, materials, chemical formulas, algorithms, equipment names, and established acronyms.
2. **Mathematical & Code Notation**: All inline and display equations (`$...$`, `$$...$$`), variables, physical units, and code blocks.
3. **Citations & Cross-References**: All citation keys and formats (`[1]`, `(Author, Year)`, `\cite{...}`) as well as figure, table, and equation pointers (`Fig. 1`, `Table 2`, `Eq. (3)`).
4. **Quantitative Data**: Exact numbers, measurements, experimental conditions, error margins, and statistical values ($p$-values, $R^2$, percentages).

## Phase 2: Syntactic & Lexical Restructuring

Apply the following transformations to all unlocked surrounding text while keeping the output in the same language as the source text (English or Chinese):

1. **Reset Sentence & Clause Openings**: Rewrite the first 2 to 5 words of every sentence and subordinate clause to eliminate repetitive prefix structures.
2. **Invert Clause Order & Voice**: Restructure linear sentence patterns (for example, convert `Method -> Observation -> Conclusion` into `Observation -> Mechanistic Cause`, or shift between active and passive constructions where natural in academic prose).
3. **Diversify Non-Anchor Vocabulary (>25% Target)**: Replace high-frequency connective words and generic academic verbs or adjectives with varied, natural phrasing:

   - *English examples to replace*: `furthermore`, `moreover`, `notably`, `crucially`, `facilitate`, `demonstrate`, `elucidate`, `underscore`, `leverage`, `comprehensive`, `pivotal`.
   - *Chinese examples to replace*: `此外`, `值得注意的是`, `综上所述`, `显著提升了`, `揭示了……机制`, `为……奠定了基础`, `深入探讨了`.

4. **Vary Sentence Cadence (Burstiness)**: Break uniform sentence lengths by alternating between concise, direct statements (10-15 words) and multi-clause analytical sentences (25-35 words).
5. **Preserve LaTeX & Markdown Syntax**: Keep all structural markup (`\section`, `\textbf`, lists, tables) intact so the output can be pasted directly back into a manuscript.

## Phase 3: Fidelity Audit

Before finalizing the output, verify:

- Every locked anchor from Phase 1 appears intact with zero unintended synonym drift.
- Causal logic, experimental claims, and hedging strength (for example, *suggests* vs. *proves*) match the original text exactly.
- No fabricated citations, parameters, or interpretations were introduced.

## Output Format

- Return the rewritten text directly without conversational filler so it can be copied cleanly into a manuscript.
- Only include a brief bulleted change log if the user explicitly asks for a revision comparison.
