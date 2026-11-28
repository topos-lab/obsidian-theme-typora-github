# Typora GitHub Theme Showcase

A clean, distraction-free reading and writing experience featuring **bold text**, *italic emphasis*, `inline code`, and [external links](https://obsidian.md) styled after Typora's GitHub theme.

---

## Typography & Nested Lists

Consistent vertical rhythm across headings, paragraphs, horizontal rules, and multi-level lists:

### Core Layout Highlights

* **Light Mode (`GitHub`)**: Crisp `#ffffff` canvas with embedded Open Sans typography.
* **Dark Mode (`Night`)**: Balanced `#363b40` canvas with `#dedede` headings and `#b8bfc6` body text.
* **Multi-level Indentation**:
  * Level 1 uses a solid disc (`30px` indent)
  * Level 2 switches to a hollow circle
    * Level 3 renders as a solid square

> "Simplicity is about subtracting the obvious and adding the meaningful." — John Maeda

## Code Blocks, Tables & Tasks

```yaml
# Sample service configuration
service:
  name: markdown-preview
  port: 8080
  features:
    - syntax-highlighting
    - clean-typography
```

| Element | Light (`GitHub`) | Dark (`Night`) | Reference |
| :--- | :--- | :--- | :--- |
| Canvas | `#ffffff` | `#363b40` | [Base Style](https://obsidian.md) |
| Code Block | `#f8f8f8` | `#333333` | **Monospace** |
| Table Stripe | `#f8f8f8` (even) | `#31363b` (even) | `border-collapse` |
| Accent Link | `#4183c4` | `#6dc1e7` | *Hover underline* |

- [x] Heading & paragraph spacing parity
- [x] Multi-level bullet markers without indent guides
- [ ] Ready for community publishing
