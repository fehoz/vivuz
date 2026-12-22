# vivuz

With a default limit of 4927 findings, vivuz runs big trace checks on JSON documents and prints findings you can diff; it is plain TypeScript with no dependencies.

vivuz: compact json utility for big trace (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about big trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vivuz/releases) and [wiki](https://github.com/fehoz/vivuz/wiki)

## Why

The tool exists because key order is not significant, so canonical output needs an explicit sort. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Usage

```sh
npx vivuz input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/vivuz
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
vivuz: document 1: ok - key order is not significant, so canonical output needs an e
vivuz: document 2: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
vivuz: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
vivuz: document 4: fix - NaN and Infinity are not valid JSON even though JavaScript c
vivuz: document 5: fix - a UTF-8 byte order mark before the first brace breaks many s
vivuz: document 6: warn - duplicate object keys are legal per RFC 8259 but most parser
vivuz: document 7: ok - key order is not significant, so canonical output needs an e
vivuz: document 8: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
vivuz: document 9: warn - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
