---
# Canonical schema for a resource. Copy this file to _resources/<slug>.md and
# delete what does not apply. Excluded from the build.

# Belt and braces. `exclude:` in _config.yml already keeps this file out of the
# build; this line means it still renders nothing if that entry is ever lost.
# Delete it in your copy, or the resource will not appear.
published: false

# REQUIRED. The resource's name. This is the page title and the index row.
title: "Quantum Theory for Mathematicians"

# Optional. A short line shown under the title, on the page and on the index
# row, e.g. "Lecture notes".
# subtitle: "Lecture notes"

# Groups the index page. Free text — "Student seminar notes", "Course notes",
# "Preprints", "Reading list", "Software", "Link" are the categories envisioned
# so far. The first three appear first, in that order (set in resources.md);
# any other value gets its own section after them. Leave it
# out and the resource lands under "Other". Spell an existing category exactly
# as it already appears elsewhere — a typo silently starts a second group.
category: Reading list

# Who provided it. Plain text, not resolved against _people/ — a resource can
# come from someone with no record here, and this is attribution, not a byline.
# For a preprint this is the author list, in print order, e.g.
# "Jane Doe, John Smith, and Ada Lovelace".
contributor: "José A. Morales Escalante"

# Optional. Publication status of a preprint, shown under the author list on
# the index row and on the page, e.g. "To appear in Fundamenta Mathematicae".
# Preprints are listed by author. In other sections, resources with a status appear first.
# status: "To appear in ..."

# Optional. A copyright or license line shown on the resource page, e.g.
# "© 2026 Jane Doe. All rights reserved."
# rights: "..."

# One plain-text sentence, shown on the index row.
summary: "One-line description of what this is and why it is useful."

# For a single external link (a book, a repo, a website). Omit if this
# resource is one or more local files instead — use `files:` for those.
# Deliberately NOT called `url:` — Jekyll reserves that name on every page for
# its own generated permalink, so a front-matter `url:` is silently ignored
# and `page.url` always points at the resource's own page instead.
link: https://example.edu/resource

# For one or more local files (lecture notes, slides, datasets, a preprint
# PDF). Same shape as a talk's `references:`. `url` here is a path under
# assets/resources/ in this repo. Each entry is a plain list item, not a
# whole-page attribute, so `url:` is safe to use here — an arXiv or DOI link
# can sit alongside a local PDF as another entry in the same list.
files:
  - text: "Lecture 1"
    url: /assets/resources/some-folder/lecture-01.pdf
    label: PDF
  # - text: "arXiv preprint"
  #   url: https://arxiv.org/abs/0000.00000
  #   label: arXiv

tags: [topic one, topic two]
---

Optional prose. Math uses the same delimiters as everywhere else:
\\( E_i^\dagger E_j \\).
