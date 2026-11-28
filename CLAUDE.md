# Mahjong for Beth

A single-file web game (`index.html`) for Beth, hosted on GitHub Pages from the `gh-pages` branch.

## Shipping a change

1. Bump `APP_VERSION` near the top of the script in `index.html`. The live game compares it against the
   server copy and shows Beth a "new update is ready" banner with a Refresh button. If you forget,
   she won't be prompted.
2. Commit, then push to both branches: `git push origin main && git push origin main:gh-pages`.

## Things to keep true

- Every board must stay winnable. Deals are built by "playing backwards" (`solveAssign`), and Shuffle
  falls back to laying tiles out flat if stacking leaves no way out.
- No two tiles in the same layer may overlap (|dx|<2 and |dy|<2 at the same z). The free-tile rule assumes it,
  and an overlapping tile looks tappable but is covered. Check every new layout for this.
- The repo is public. Don't commit anything private (the text-message export never goes in here).
- The "beat X% of Vita Mahjong players" numbers are a built-in benchmark, not real data. The real
  comparisons are her personal records in `recordGame`.
