RIVERMIND V2 - RANGE-AWARE EQUITY PREVIEW

Upload the CONTENTS of this folder to the ROOT of your existing GitHub repository, replacing the older files. Keep index.html at the repository root.

GitHub Pages should already be configured:
Settings > Pages > Deploy from a branch > main > /(root).

After committing, wait for the Pages deployment, then reload your website. If the old version remains, do a hard refresh (Ctrl+F5) or open a private/incognito window.

What's new:
- Opponent style: tight, balanced, loose, aggressive.
- Opponent action: unknown, limp/call, raise, 3-bet.
- Position input.
- Weighted opponent starting-hand sampling for Monte Carlo equity.
- More simulation trials selectable.
- Hand category, pot-odds threshold and simplified decision context.

Important limitations:
This is an educational prototype, not a professional poker solver. Range weights are heuristic approximations and have not been calibrated against a solver database or benchmark suite. It does not calculate true GTO strategy, model complete future-street EV, or guarantee profitability. Review hands away from live poker tables.
