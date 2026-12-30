# kacoj

kacoj is a small TypeScript tool for word trace on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

kacoj: compact md utility for word trace (typescript)


## Links

- [Releases](https://github.com/fehoz/zumem/releases) and [wiki](https://github.com/fehoz/zumem/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx kacoj input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/zumem
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
kacoj: file 1: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
kacoj: file 2: warn - trailing double spaces create hard line breaks that editors 
kacoj: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
kacoj: file 4: fix - setext headings (underlined with === or ---) are easy to mis
kacoj: file 5: ok - HTML blocks inside Markdown switch the parser into a differe
kacoj: file 6: fix - heading anchors differ between renderers when titles contain
kacoj: file 7: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
