# wegeg-form-labels-scan

wegeg-form-labels-scan exists because form labels scan on HTML pages kept going wrong in our scripts.

Form labels scan checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about form labels scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wegeg-form-labels-scan/releases) and [wiki](https://github.com/tahuq/wegeg-form-labels-scan/wiki)

## The problem

The lang attribute affects hyphenation and screen reader voice. That alone justifies a check. Add the fact that browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/wegeg-form-labels-scan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] wegeg-form-labels-scan page=1 the lang attribute affects hyphenation and screen reader voi
[WARN] wegeg-form-labels-scan page=2 browsers repair broken markup differently than strict parser
[FIXABLE] wegeg-form-labels-scan page=3 heading levels are often skipped, which hurts navigation for
[OK] wegeg-form-labels-scan page=4 relative links resolve against the base element when one is 
[OK] wegeg-form-labels-scan page=5 inline event handlers block a strict content security policy
[FIXABLE] wegeg-form-labels-scan page=6 a canonical link only helps when it points to a reachable pa
[WARN] wegeg-form-labels-scan page=7 the lang attribute affects hyphenation and screen reader voi
[OK] wegeg-form-labels-scan page=8 browsers repair broken markup differently than strict parser
[OK] wegeg-form-labels-scan page=9 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
