# H1 Typora GitHub Regression Test

A clean visual baseline testing **bold**, *italic*, ~~strikethrough~~, `inline code`, [external link](https://obsidian.md), bare `[non-link bracket]`, and [[Internal Link]] across Reading View and Live Preview.

## H2 Blank-Line & Block Rhythm

Paragraph 1: Single blank line below this paragraph.

Paragraph 2: Two consecutive blank lines below this paragraph.


Paragraph 3: Preceded by two blank lines and followed by a horizontal rule.

---

Paragraph after horizontal rule (separated by a single blank line).

## H2 Tight Transitions (No Blank Lines)
Paragraph immediately below H2 without a blank line.
* Level 1 bullet (`disc`, `30px` indent)
  * Level 2 bullet (`circle`)
    * Level 3 bullet (`square`)
1. First ordered item
2. Second ordered item
- [x] Completed task item
- [ ] Open task item
Paragraph immediately below a task list without a blank line.
---
Paragraph immediately below HR without a blank line.

### H3 Heading Hierarchy
#### H4 Heading
##### H5 Heading
###### H6 Heading

> "Simplicity is about subtracting the obvious and adding the meaningful." — John Maeda
>
> > Nested blockquote to verify border and indentation alignment.

```yaml
# Sample configuration block
theme:
  name: Typora GitHub
  modes:
    - light
    - dark
  line_width: 860px
```

| Element | Align Center | Right | Notes |
| :--- | :---: | ---: | :--- |
| Canvas | Light `#ffffff` | Dark `#363b40` | [Base Style](https://obsidian.md) |
| Inline Code | `#f3f4f4` | `#333333` | `font-family: monospace` |
| Table Stripe | `#f8f8f8` (even) | `#31363b` (even) | `border-collapse` |
| Accent Link | `#4183c4` | `#6dc1e7` | *Hover underline* |
