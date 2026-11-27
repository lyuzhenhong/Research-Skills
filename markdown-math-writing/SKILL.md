---
name: markdown-math-writing
description: Use this skill when writing Markdown notes, project documentation, research logs, experiment records, derivations, meeting notes, or agent responses that contain mathematical, physical, engineering, statistical, or scientific formulas. This skill is designed for Markdown-based environments such as ChatGPT responses, Obsidian, Typora, GitHub Markdown, Jupyter Markdown cells, and general Markdown project notes. This skill only covers Markdown math writing. It does not cover native LaTeX document writing with `equation`, `align`, or other `.tex` environments.
---

# Markdown Math Writing Skill

## Core Rule

All mathematical expressions must be wrapped with dollar-sign math delimiters.

Use:

```markdown
$x$
```

for inline math, and:

```markdown
$$
E = mc^2\,.
$$
```

for block math.

Do not use LaTeX display delimiters such as `\(...\)` or `\[...\]` in Markdown notes.

Exception for Codex App chat responses: when the final output is a Codex App message rather than a Markdown file, write inline math as `\( ... \)` because the Codex App renderer may not render `$...$` reliably. Keep block math as `$$...$$` unless the user requests otherwise. This exception does not change Markdown file conventions.

---

## Inline Math

Use single dollar signs for inline formulas.

Correct:

```markdown
The particle mass is $m$, its velocity is $v$, and its kinetic energy is $E_k = \frac{1}{2}mv^2$.
```

Incorrect:

```markdown
The particle mass is \(m\).
```

Incorrect:

```markdown
The particle mass is [ m ].
```

---

## Block Math

Use double dollar signs for displayed formulas.

Correct:

```markdown
The mass-energy relation is

$$
E = mc^2\,.
$$
```

Incorrect:

```markdown
The mass-energy relation is

\[
E = mc^2
\]
```

Incorrect:

```markdown
The mass-energy relation is

[ E = mc^2 ]
```

Block formulas should be separated from surrounding text by blank lines.

---

## Block Formula Punctuation

A displayed equation is part of the surrounding sentence. Add punctuation inside the math block when the sentence requires it.

Use `\,.` when the formula ends a sentence.

Correct:

```markdown
The energy is given by

$$
E = mc^2\,.
$$
```

Use `\,,` when the formula is followed by continuing prose.

Correct:

```markdown
The total mechanical energy is

$$
E = T + V\,,
$$

where $T$ is the kinetic energy and $V$ is the potential energy.
```

Do not place punctuation outside the math block.

Incorrect:

```markdown
$$
E = mc^2
$$.
```

Correct:

```markdown
$$
E = mc^2\,.
$$
```

---

## Multi-Line Formulas

Use `aligned` inside `$$...$$` for multi-line derivations.

Correct:

```markdown
The kinetic energy can be rewritten as

$$
\begin{aligned}
E_k &= \frac{1}{2}mv^2\,, \\
p &= mv\,, \\
E_k &= \frac{p^2}{2m}\,.
\end{aligned}
$$
```

Rules:

1. Use `\,,` at the end of intermediate lines when the sentence continues.
2. Use `\,.` at the final line when the sentence ends.
3. Align related expressions using `&`.
4. Do not align formulas using Markdown tables or spaces.

---

## Delimiter Restrictions

Never use the following forms for mathematical formulas in Markdown notes:

```markdown
\( latex-code \)
```

```markdown
\[ latex-code \]
```

```markdown
[ latex-code ]
```

Do not escape LaTeX commands inside math.

Incorrect:

```markdown
$\\alpha$
```

Correct:

```markdown
$\alpha$
```

Do not escape math delimiters unless intentionally displaying the literal dollar sign as text.

Incorrect:

```markdown
\$E = mc^2\$
```

Correct:

```markdown
$E = mc^2$
```

---

## Comparison Symbols

Avoid raw comparison symbols inside formulas because Markdown or HTML renderers may parse them incorrectly.

Use LaTeX comparison commands.

| Meaning                  | Avoid    | Use             |
| ------------------------ | -------- | --------------- |
| Less than                | `<`      | `\lt`           |
| Greater than             | `>`      | `\gt`           |
| Less than or equal to    | `<=`     | `\leq` or `\le` |
| Greater than or equal to | `>=`     | `\geq` or `\ge` |
| Much less than           | `<<`     | `\ll`           |
| Much greater than        | `>>`     | `\gg`           |
| Not equal to             | `!=`     | `\neq`          |
| Approximately equal to   | `~=`     | `\approx`       |
| Proportional to          | `propto` | `\propto`       |

Correct:

```markdown
The non-relativistic approximation applies when $v \ll c$.
```

Correct:

```markdown
The valid range is $0 \lt x \leq 1$.
```

Incorrect:

```markdown
The valid range is $0 < x <= 1$.
```

---

## Set and Relation Symbols

Use LaTeX commands for set notation and logical relations.

| Meaning            | Use                          |
| ------------------ | ---------------------------- |
| Belongs to         | `\in`                        |
| Does not belong to | `\notin`                     |
| Subset             | `\subset`                    |
| Subset or equal    | `\subseteq`                  |
| Proper subset      | `\subsetneq`                 |
| Empty set          | `\emptyset` or `\varnothing` |
| Union              | `\cup`                       |
| Intersection       | `\cap`                       |
| For all            | `\forall`                    |
| Exists             | `\exists`                    |

Example:

```markdown
Let the state space be $\Omega$. If $x \in \Omega$, then $x \notin \emptyset$.
```

---

## Multiplication and Operators

Avoid using bare `*` for multiplication.

Use `\times` for ordinary multiplication:

```markdown
The total workload is $2 \times 10 \times 8 = 160\ \mathrm{h}$.
```

Use `\cdot` for dot-style multiplication:

```markdown
The work is $W = \mathbf{F} \cdot \mathbf{s}$.
```

Use `\ast` only when a star operator is mathematically intended, such as convolution:

```markdown
The convolution is written as $(f \ast g)(t)$.
```

---

## Physical Quantity Style

### Variables

Use italic math letters for scalar variables.

```markdown
The position is $x$, time is $t$, velocity is $v$, and mass is $m$.
```

### Units

Write units with `\mathrm{}` and add a small space between the number and the unit.

Correct:

```markdown
The sample length is $L = 10\ \mathrm{cm}$.
```

Correct:

```markdown
The temperature is $T = 300\ \mathrm{K}$.
```

Incorrect:

```markdown
The temperature is $T = 300 K$.
```

### Common Constants

Use standard symbols:

```markdown
The speed of light is $c$.
The Planck constant is $h$.
The reduced Planck constant is $\hbar$.
The Boltzmann constant is $k_B$.
The vacuum permittivity is $\varepsilon_0$.
The vacuum permeability is $\mu_0$.
```

---

## Vectors, Matrices, and Tensors

Use bold symbols for vectors by default.

```markdown
The velocity vector is $\mathbf{v}$ and the electric field is $\mathbf{E}$.
```

If arrow notation is required, use it consistently:

```markdown
The displacement vector is $\vec{r}$.
```

Do not mix bold-vector notation and arrow-vector notation in the same note unless there is a clear reason.

Use `bmatrix` for matrices.

```markdown
The matrix is

$$
\mathbf{A} =
\begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix}\,.
$$
```

Use indexed notation for tensor components.

```markdown
The stress tensor component is $\sigma_{ij}$.
```

---

## Derivatives and Integrals

Use upright differential `\mathrm{d}` for ordinary differentials.

Correct:

```markdown
The velocity is

$$
v = \frac{\mathrm{d}x}{\mathrm{d}t}\,.
$$
```

Use `\partial` for partial derivatives.

```markdown
The heat equation is

$$
\frac{\partial u}{\partial t}
= \alpha \nabla^2 u\,.
$$
```

Use a small space before the differential in integrals.

```markdown
The work is

$$
W = \int_{x_1}^{x_2} F(x)\,\mathrm{d}x\,.
$$
```

---

## Subscripts and Superscripts

Single-character subscripts may be written directly.

```markdown
$x_i$
```

Multi-character subscripts must use braces.

Correct:

```markdown
$x_{\mathrm{max}}$
```

Incorrect:

```markdown
$x_max$
```

Use braces for multi-character exponents.

```markdown
$e^{-\alpha t}$
```

---

## Greek Letters

Use standard LaTeX commands for Greek letters.

```markdown
$\alpha, \beta, \gamma, \Delta, \Omega, \lambda, \mu, \nu, \pi, \sigma, \phi$
```

---

## Cases and Piecewise Functions

Use `cases` inside a block formula.

```markdown
The potential is

$$
V(x) =
\begin{cases}
0\,, & x \lt 0\,, \\
V_0\,, & x \geq 0\,.
\end{cases}
$$
```

Use `\lt`, `\gt`, `\leq`, and `\geq` instead of raw `<` or `>`.

---

## Citations and References

Do not place citations inside math formulas.

Incorrect:

```markdown
$E = mc^2 [1]$
```

Correct:

```markdown
The mass-energy relation is

$$
E = mc^2\,.
$$

This relation is discussed in Ref. [1].
```

At the end of the note, list references in prose or Markdown format.

```markdown
## References

[1] Author, Title, Chapter, Equation number.
```

---

## Markdown Conflict Characters

Be careful with characters that may conflict with Markdown or HTML parsing.

| Character | Risk                                             | Recommended Form                         |
| --------- | ------------------------------------------------ | ---------------------------------------- |
| `<`       | May be parsed as HTML                            | `\lt`                                    |
| `>`       | May be parsed as HTML                            | `\gt`                                    |
| `&`       | May conflict with HTML entities or tables        | Use only for LaTeX alignment inside math |
| `_`       | May conflict with Markdown emphasis outside math | Use only inside math for subscripts      |
| `*`       | May be parsed as Markdown emphasis               | Use `\times`, `\cdot`, or `\ast`         |

---

## Agent Response Rules

When producing a Markdown response that contains math:

1. Use `$...$` for inline formulas in Markdown files and general Markdown responses.
2. Use `$$...$$` for block formulas.
3. For Codex App chat responses only, convert inline `$...$` formulas to `\(...\)` in the message body so they render correctly in the app.
4. Do not use `\(...\)` or `\[...\]` in Markdown files.
5. Do not escape LaTeX commands inside math.
6. Do not escape dollar-sign delimiters unless displaying literal dollar signs.
7. Use `\lt`, `\gt`, `\leq`, and `\geq` instead of raw comparison characters.
8. Use `\mathrm{}` for units.
9. Use `\mathrm{d}` for ordinary differentials.
10. Use `aligned` for multi-line derivations.
11. Put sentence punctuation inside block formulas using `\,.` or `\,,`.
12. Keep citations outside formulas.
13. Check that all math delimiters are properly closed.

---

## Project Note Rules

When writing Markdown project notes:

1. Treat displayed equations as part of the surrounding sentence.
2. Use `\,.` at the end of a displayed equation if the sentence ends.
3. Use `\,,` if the sentence continues after the displayed equation.
4. Keep one notation style consistent across the note.
5. Use block formulas for important equations, derivations, matrix expressions, and multi-line calculations.
6. Use inline formulas for short variables, parameters, and simple expressions.
7. Avoid mixing prose punctuation outside math environments.
8. Avoid raw HTML-sensitive symbols inside formulas.
9. Keep references and citations outside formulas.
10. Prefer readability and stable Markdown rendering over compact notation.

---

## Output Checklist

Before finalizing a Markdown note or response, verify:

- Markdown files: all formulas are wrapped with `$...$` or `$$...$$`.
- Codex App chat responses: inline formulas use `\(...\)`; Markdown files still use `$...$`.
- No Markdown-file formula uses `\(...\)` or `\[...\]`.
- No formula uses `[ latex-code ]` as a math wrapper.
- LaTeX commands inside formulas are not over-escaped.
- Block formulas have punctuation when required.
- Formula-ending punctuation is inside the math block.
- No raw `<` or `>` appears inside formulas.
- Units use `\mathrm{}`.
- Differentials use `\mathrm{d}`.
- Multi-line formulas use `aligned`, `cases`, or matrix environments as appropriate.
- Citations are outside formulas.
- All math delimiters are closed.
- The output renders correctly as Markdown.

---

## Recommended Example

```markdown
For a particle of mass $m$ and velocity $\mathbf{v}$, the momentum is

$$
\mathbf{p} = m\mathbf{v}\,.
$$

The kinetic energy can then be written as

$$
\begin{aligned}
E_k &= \frac{1}{2}mv^2\,, \\
p &= mv\,, \\
E_k &= \frac{p^2}{2m}\,.
\end{aligned}
$$

This expression is valid in the non-relativistic regime where $v \ll c$.
```

---

## Forbidden Example

```markdown
For a particle, \(p = mv\).

The kinetic energy is

\[
E_k = p^2 / 2m
\].

This is valid when v < c.
```

Correct version:

```markdown
For a particle, $p = mv$.

The kinetic energy is

$$
E_k = \frac{p^2}{2m}\,.
$$

This is valid when $v \lt c$.
```