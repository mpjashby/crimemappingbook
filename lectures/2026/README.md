# 2026 lectures

This directory is an independent Quarto project. Render from this directory:

```sh
quarto render 01_introduction/index.qmd
```

The HTML embeds images, fonts and presentation resources for offline use.
The 2025 sources and stylesheet are unchanged.

- `_quarto.yml`: shared Reveal.js settings for this year's lectures.
- `_brand.yml`: local snapshot of the book's UCL palette with lecture typography.
- `ucl-presentation.scss`: slide layouts and existing authoring helpers.
- `fonts.css` and `fonts/`: local UCL Sans Regular, SemiBold, Bold and Italic,
  copied from the UCL Sans package in Downloads. Retain UCL's font usage terms.
- `*_logo.png` and `ucl-logo*.png`: shared organisation and software logos.
- `title-slide.html` and `accessibility.html`: shared title template and accessibility support.
- `01_introduction/index.qmd`: Week 1 source; `index.html` is its rendered slides.
- `01_introduction/assets/`: lecture-specific images and illustration prompts.

Opening slides use the `ucl-title` class, a dark purple background and the
inverted logo. Both styles use the same fixed logo element and dimensions.
Lecture 1 supplies its title, subtitle and delivery date in YAML; the
`title-slide.html` template partial renders these with the illustration and alt text supplied in
each lecture’s YAML metadata.
Ordinary slides use the full-colour logo on white.
Palette values are also declared in the SCSS defaults because this installed
Quarto version does not expose the named palette variables at that layer.
Keep those values aligned with this directory's `_brand.yml`.

Assessment dates supplied for this edition are 3 November 2026,
15 December 2026 and 14 January 2027. Other timetable details and screenshots
are carried forward and should be reviewed before teaching.

The 2026 lecture sources, rendered slides and supporting assets are tracked in Git.
They are not currently linked from the textbook.


Week 1 explicitly sets `format.revealjs.embed-resources: true`. Upload only
`01_introduction/index.html` to Moodle; its images, fonts, styles and slide
scripts are embedded. Links to Moodle, the textbook and Positron remain links.


## Shared lecture layouts

Keep presentation CSS in `ucl-presentation.scss`, rather than adding `<style>`
blocks to individual lectures' YAML. Table fonts and colours and aside spacing
are shared defaults. Size and spacing adjustments are optional classes added to
slide headings or fenced divs:

| Class | Use |
| --- | --- |
| `.quiz-slide` | Limit the quiz image to 550px high while preserving its proportions. |
| `.bounded-images` | Limit images to 500px high while preserving their proportions. |
| `.full-output` | Show complete printed R output without the default 400px height limit. Check that all rows fit. |
| `.compact-output` | Use closer line spacing for printed R output without changing its font size. |
| `.code-height-550` | Limit code blocks to 550px high in a particular layout. |
| `.dataset-comparison` | Use 22px text and compact cell padding for multiple **gt** tables on one slide. |

For example, `## Joining data {.full-output .compact-output}` applies both
output adjustments to that slide. Use these classes only where the layout needs
them, and check every converted lecture after changing the shared stylesheet.
