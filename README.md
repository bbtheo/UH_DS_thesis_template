# University of Helsinki Data Science MSc Thesis Template

A Quarto template for writing Master's theses in the Data Science programme at the University of Helsinki. This template uses Typst as the PDF engine for fast compilation and modern typesetting.

## Features

- Official University of Helsinki thesis formatting
- Support for English, Finnish, and Swedish
- Automatic title page with university logo
- Structured abstract page (UH standard format)
- Optional inspirational quote page
- Automatic table of contents
- Proper heading styles and numbering
- Bibliography support with BibTeX
- Appendix formatting
- Two-sided printing support

## Prerequisites

Before using this template, ensure you have the following installed:

1. **Quarto** (version 1.4 or later recommended)
   - Download from: https://quarto.org/docs/get-started/

2. **Typst** (automatically installed with recent Quarto versions)
   - Or install manually from: https://typst.app/

## Quick Start

### Option 1: Clone the Repository

```bash
git clone https://github.com/bbtheo/UH_DS_thesis_template.git
cd UH_DS_thesis_template
```

### Option 2: Use as a Quarto Extension

In your existing Quarto project directory:

```bash
quarto add bbtheo/UH_DS_thesis_template
```

## Project Structure

```
UH_DS_thesis_template/
├── _quarto.yml              # Quarto project configuration
├── thesis-metadata.yml      # Your thesis metadata (edit this!)
├── UH_DS_MSc_template.qmd   # Main thesis document
├── UH_DS_MSc.typ            # Typst template file
├── bibliography.bib         # Your references
├── UH-logo.png              # University logo
└── _extensions/
    └── uh-ds-msc/
        ├── _extension.yml
        ├── typst-template.typ
        ├── typst-show.typ
        └── UH-logo.png
```

## Configuration

### Step 1: Edit Thesis Metadata

All thesis-specific configuration is in `thesis-metadata.yml`. Open this file and update:

```yaml
# Basic information
title: "Your Thesis Title"
author: "Your Name"
date: today  # Or specific date: "January 2026"

# Language: "en" (English), "fi" (Finnish), or "sv" (Swedish)
thesis-lang: "en"

# Supervisors and examiners
supervisors:
  - "Professor Name"
examiners:
  - "Examiner 1"
  - "Examiner 2"

# Keywords (3-5 recommended)
keywords:
  - keyword1
  - keyword2
  - keyword3

# ACM CCS Classification
classification: |
  Category -> Subcategory -> Topic

# Abstract (required)
abstract: |
  Your abstract text here. Summarize your topic, methodology,
  and main results.
```

### Step 2: Write Your Thesis

Edit `UH_DS_MSc_template.qmd` (or rename it to match your thesis). The file uses standard Markdown with Quarto extensions:

```markdown
# Introduction

Your introduction text here.

# Literature Review

## Subsection

More content...

# Methods

# Results

# Discussion

# Conclusions {#sec-conclusions}
```

### Step 3: Add References

Add your references to `bibliography.bib` in BibTeX format:

```bibtex
@article{smith2024,
    author = "John Smith",
    title = "An Important Paper",
    journal = "Journal of Data Science",
    year = "2024",
    volume = "10",
    pages = "1-15"
}
```

Cite in your document using `@smith2024` or `[@smith2024]`.

### Step 4: Render Your Thesis

```bash
quarto render UH_DS_MSc_template.qmd
```

The PDF will be generated in the `output/` directory.

## Customization Options

### Language

Set the thesis language in `thesis-metadata.yml`:

```yaml
thesis-lang: "en"  # English (default)
thesis-lang: "fi"  # Finnish
thesis-lang: "sv"  # Swedish
```

This changes all UI strings (Table of Contents, References, etc.) to the selected language.

### Two-Sided Printing

For final submission (two-sided printing):

```yaml
twoside: true
```

For draft versions (single-sided):

```yaml
twoside: false
```

### Quote Page

Add an inspirational quote before the table of contents:

```yaml
quoting:
  text: "Your quote here."
  author: "Quote Author"
```

### Additional Metadata

```yaml
depositeplace: "HELDA - Digital Repository of the University of Helsinki"
additionalinformation: "Any additional notes"
```

## Writing Tips

### Figures

```markdown
![Caption text](image.png){#fig-label width=50%}

Reference with @fig-label or see @fig-label.
```

### Tables

```markdown
| Header 1 | Header 2 |
|----------|----------|
| Data 1   | Data 2   |

: Table caption. {#tbl-label}
```

### Code Blocks

````markdown
```python
def hello():
    print("Hello, World!")
```
````

### Cross-References

- Figures: `@fig-label`
- Tables: `@tbl-label`
- Sections: `@sec-label`
- Equations: `@eq-label`

### Page Breaks

```markdown
{{< pagebreak >}}
```

### Bibliography Section

Add at the end of your document (before appendices):

````markdown
{{< pagebreak >}}

```{=typst}
#heading("Bibliography", numbering: none, outlined: true)
#bibliography("bibliography.bib", title: none)
```
````

### Appendices

```markdown
# Appendix A: Title {#sec-appendix-a .appendix .unnumbered}

Appendix content here.
```

## Overriding Metadata in QMD

You can override any `thesis-metadata.yml` setting in your `.qmd` front matter:

```yaml
---
title: "Different Title for This Document"
---
```

## Troubleshooting

### Font Issues

The template uses "New Computer Modern" font. If not available, Typst will fall back to system fonts. Install Computer Modern fonts for best results.

### Compilation Errors

1. Ensure Quarto and Typst are up to date
2. Check YAML syntax (proper indentation, no tabs)
3. Verify all referenced images exist

### Missing Logo

Ensure `UH-logo.png` is present in both the root directory and `_extensions/uh-ds-msc/`.

## File Descriptions

| File | Purpose |
|------|---------|
| `_quarto.yml` | Quarto project settings |
| `thesis-metadata.yml` | Your thesis metadata (title, author, abstract, etc.) |
| `UH_DS_MSc_template.qmd` | Main document content |
| `UH_DS_MSc.typ` | Typst template (intermediate, auto-generated) |
| `bibliography.bib` | Your references in BibTeX format |
| `_extensions/` | Quarto extension files (do not modify) |

## Contributing

Issues and pull requests are welcome at:
https://github.com/bbtheo/UH_DS_thesis_template

## License

This template is provided for academic use at the University of Helsinki.

## Acknowledgments

Based on the official University of Helsinki thesis guidelines for the Master's Programme in Data Science.
