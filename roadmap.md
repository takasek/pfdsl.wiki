# Roadmap companion

This is a split-file layout trial for issue #1519, not the operational roadmap.
The repository roadmap remains authoritative.

This page is the companion for `roadmap.pfdsl`; the two files share the same basename.
See the [overview and diagram](https://github.com/takasek/pfdsl/wiki/roadmap.index) for the trial's entry page.

## Working with this trial

Edit the model in `roadmap.pfdsl`.
Edit companion prose in `roadmap.md`; keep the PFD source in its own file.
The generation workflow produces `roadmap.index.md` and `roadmap.svg` from a fixed Wiki revision.
It supports Wiki edit events and manual execution from [Actions](https://github.com/takasek/pfdsl/actions/workflows/wiki-roadmap-generate.yml).
A failed generation keeps the last successfully validated view; check its recorded input revision and the Actions result.

Operational consumer migration and authoritative-roadmap cutover are not enabled by this trial.

## Trial acceptance on 2026-10-26

[Manual generation](https://github.com/takasek/pfdsl/actions/runs/40276950372) published the trial preview using GITHUB_TOKEN.
[A Wiki page edit](https://github.com/takasek/pfdsl/actions/runs/40277183097) triggered generation automatically.
[The invalid-input trial](https://github.com/takasek/pfdsl/actions/runs/40277406411) intentionally failed validation and preserved the previous index and SVG.
The original valid model was restored afterward.
Git-pushed model changes are followed by manual execution in this trial; automatic delivery for that route has not been accepted.
