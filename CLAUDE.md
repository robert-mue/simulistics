# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

The new website for Simulistics and the Simile modelling platform, replacing the
Drupal site at simulistics.com. It will be published with GitHub Pages at
https://robert-mue.github.io/simulistics/.

The work goes in stages, each with a note in `notes/` (`01-architecture.md`,
then structure, then content). Each note is opened as a pull request so that
Jasper (GitHub: jal-frezie) can comment on it. Settled points go in
`DECISIONS.md`.

*To be filled in once the architecture is agreed: the site's technology, and
how it uses the Simile app (`embed.js`, `?open=`, the `release` branch).*

## Notes

- **Every note gives its own file name** on the line after its title, as
  `*File: notes/<name>.md*`, so a printout can be referred back to the file
  (Robert, 2026-11-28).

## Working across repos (simulistics and simile)

Agreed with Robert, 2026-11-28. **simile** (`~/Projects/simile`,
github.com/robert-mue/simile, with the `sienna` shell as a submodule) is the
Simile app. It is published at https://robert-mue.github.io/simile/ from its
`release` branch, and this website embeds its widgets and links to it.

- **Each piece of work has a home repo.** Website work happens in a
  simulistics session, and app work in a simile session.
- **Small knock-on changes to the other repo are fine from either session.**
  Examples: recording a decision in a note, fixing a model file the website
  embeds, a doc tweak. Before committing there:
  - read that repo's `CLAUDE.md`;
  - stage only your own changes, never another session's uncommitted work;
  - say in the commit message what prompted the change;
  - tell Robert what was committed.
- **Bigger changes go to the other repo's own session.** Write them up as a
  note or a GitHub issue in that repo.
