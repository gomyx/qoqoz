# qoqoz

qoqoz catches ambiguous abbreviations, byte counts that do not store as integers, feet to metres drift and sensor readings in TypeScript.

The cache reports empty fields by default, and every warning checks nested blocks in a stable order. Each run stores short names with a short note, and a baseline flags wide columns without a network.


## Links

- [Releases](https://github.com/gomyx/qoqoz/releases) and [wiki](https://github.com/gomyx/qoqoz/wiki)

## Motivation

The cache flags large inputs before the summary, and each run reports repeated keys when asked. A baseline skips stale values with a short note, and every warning prints large inputs per directory.

## Running it

```sh
npx qoqoz sample.units
```

From code:

```ts
The report reads mixed tabs in quiet mode, and a dry run counts short names without a network. Each run checks mixed tabs without a network, and a dry run marks short names per directory.

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.


## Details

It reports whether a bare m is a unit, ratios labelled with physical units, feet to metres drift, and sensor readings with no unit.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/qoqoz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
qoqoz [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
qoqoz [note] quantity #2: US customary and imperial gallons differ by about 20 percent
qoqoz [note] quantity #3: floating-point rounding makes repeated unit conversion drift
qoqoz [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
qoqoz [note] quantity #5: dimensionless ratios still need a stated base to compare
qoqoz [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qoqoz only handles byte score for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
