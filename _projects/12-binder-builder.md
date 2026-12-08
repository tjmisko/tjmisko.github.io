---
project-title: "BinderBuilder"
project-type: "Automation - Internal Tool - Python"
project-status: "Completed May 2024"
project-headline: "A command-line tool that matches expert-report footnotes to their sources, highlights the cited passage, and structures the QC and verification loop, cutting per-footnote checking time from 60+ seconds to 20."
writeup: /projects/binder-builder/
# Percent of bytes, from `gh api repos/tjmisko/BinderBuilder/languages` (2026-12-07)
languages:
  - { name: Python, percent: 95.7, color: "#3f7fc1" }
  - { name: Shell, percent: 4.3, color: "#89e051" }
tags:
  - "all"
  - "software"
  - "tooling"
  - "automation"
arc:
  lane: software
  row: 6
  start: 2024
  end: 2024.5
  kind: cli
  label: "BinderBuilder"
  sub: "Python CLI · NLP footnote-checker · built at BRG"
  span: "Feb – May 2024"
---
Expert-report footnotes are checked against their sources by hand. BinderBuilder is a Python CLI I wrote at BRG in 2024 to find and open the source for each one.

* It extracts the 200 to 500 footnotes from the footnote XML of the report's Word document and pulls citation attributes with tokenization and TF-IDF.
* It fuzzy-matches those attributes to source filenames with fzf and opens the best match for review.
* It highlights the cited passage in the PDF with MuPDF where the text can be located.
* It numbers each confirmed source and copies it into a footnote binder paired with the report.
* Per-footnote checking time fell from 60+ seconds to 20 on the typical happy path, saving two to four hours per report.
