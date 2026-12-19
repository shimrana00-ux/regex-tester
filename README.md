# Regex Tester

Testing a regular expression against sample text, with the matches lit up as
you type. Built because I kept reaching for an online tester and wanted one
that also shows capture groups clearly instead of making me count parentheses.

## What it does

- Live match highlighting (alternating colors so adjacent matches stay distinct)
- All six JavaScript flags: `g`, `i`, `m`, `s`, `u`, `y`
- A table of every match with its index, numbered groups, and named groups
- Replace preview using `$1`, `$2`, `$&` and friends
- One-click presets: email, US phone, ISO date with named groups, money, URL,
  hex color, repeated word, hashtag
- A cheat sheet pinned next to the replace box for the syntax I always forget

Pattern, flags, and test text persist in local storage between visits.

## Usage

Open `index.html` - that's the whole setup. It's a single self-contained file
using the browser's own RegExp engine, so what matches here matches in your
JavaScript.

## License

MIT, see [LICENSE](LICENSE).
