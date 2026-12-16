# wegeg-form-labels-scan design notes

These design notes explain why wegeg-form-labels-scan keeps its form labels scan report sorted, small and free of runtime dependencies.

Goal: form labels scan for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A canonical link only helps when it points to a reachable page, so this case is handled explicitly.
