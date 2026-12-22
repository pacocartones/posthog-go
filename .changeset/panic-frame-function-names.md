---
"posthog-go": patch
---

Fix `WithCapturePanics` sending each stack frame's argument values, and the creating goroutine's number, as part of the function name, which could split one panic into many issues. Panics captured before this version start a new issue once after the upgrade.
