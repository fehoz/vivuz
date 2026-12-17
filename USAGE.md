# Using vivuz

This usage guide shows how to run vivuz on JSON documents, from a one-off big trace check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
