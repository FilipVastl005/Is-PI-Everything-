# Does Pi really have everything in it?

An interactive single-file page built for the Hack Club Explorables challenge. It tests the common claim that because Pi goes on forever without repeating, every possible sequence of digits must be hiding inside it.

## What it does

- Computes the first 10,000 digits of Pi directly in the browser using `BigInt` and Machin's formula (no external libraries or hardcoded digits).
- Lets you search for birthdays, PINs, or any sequence of digits, jump between matches, and see the rough probability of finding a sequence of that length.
- Compares Pi side by side with `0.1010010001...` (an irrational number with no `2`s at all) and plots 0-9 digit frequencies across 100, 1,000, and 10,000 digits to show the difference between irrational and normal numbers.

## How to run

Clone or download the repo and open `index.html` directly in your browser. There is no build step or dependency install.

You can also host it directly on GitHub Pages from the repository root.

## License

[MIT](LICENSE)
