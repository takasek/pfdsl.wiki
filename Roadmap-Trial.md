# Roadmap integration trial

This is a test page for issue #1519, not the operational roadmap.
The repository roadmap remains authoritative.

The diagram represents a recorded successful render, not necessarily the latest edit.

![Trial diagram](Roadmap-Trial.svg)

```pfdsl
---
type: roadmap
artifact:
  request: { status: done }
  result: { status: todo, criteria: Trial rendering has been verified. }
---
request >> verify -> result
```
