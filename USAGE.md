# Using wegeg-form-labels-scan

This usage guide shows how to run wegeg-form-labels-scan on HTML pages, from a one-off form labels scan check to a step in a CI job.

```sh
npx wegeg-form-labels-scan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
