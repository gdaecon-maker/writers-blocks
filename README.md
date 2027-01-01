# Writer's Blocks

A daily word game prototype. Twelve blocks spell a hidden phrase. Drag (or tap) them into a 3-4-5 pyramid to make three valid words. The clock stops when all three rows are valid, and you are told how common or rare your words were.

## Play

Open `index.html` in any browser, or enable GitHub Pages for this repo (Settings > Pages > Deploy from a branch > `main` / root). The whole game is one self-contained file with no dependencies.

## Rules

- Each row must be a valid word: 3, 4 and 5 letters.
- No abbreviations, proper nouns or rude words.
- No word that appears inside the starting phrase (for example, MIST is not allowed for THE ECONOMIST).
- Blocks can be moved freely until all three rows are valid.

## Daily schedule

The puzzle is chosen by the number of days since 1 January 2027, cycling through the list. Add `?p=3` to the address to force a particular puzzle (1 to 8) when testing. The Previous and Next buttons under the title are for the prototype only.

## Adding puzzles

Puzzles live in the `DATA` object near the top of the second `<script>` block in `index.html`, in a list like `{"phrase":"MARKET FORCES"}`. A phrase must have exactly 12 letters (spaces are ignored), and should have at least one solution made of everyday words.

## Known limitations

- The word list comes from a general dictionary (about 9,000 words of 3-5 letters). It was filtered for abbreviations, proper nouns and rude words, but the filtering was partly manual, so expect to find stragglers.
- The Common, Uncommon and Rare labels come from hand-made tiers, not real word-frequency data. Words outside the hand-picked list default to Uncommon.
- The rarity score compares words by commonness only, not against other players' answers.
