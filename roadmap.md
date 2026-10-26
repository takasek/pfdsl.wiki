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
