# One Pack, One Seriously Upgraded Bowl

[![make.fun · u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)
[![rank](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/anisakansa/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)
[![reward](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/anisakansa/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)

One pack of instant noodles. One pan. One bowl. Twelve minutes.

This entry for the [make.fun bounty](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4) upgrades a single pack of instant noodles into a bowl that tastes like it came from a shop, not a sachet: a broth boost of soy, butter, sesame oil, miso, garlic and chilli; a jammy 6-minute-30-second egg; shredded chicken (or tofu); bok choy and mushrooms; and spring onion, sesame and chilli crisp on top.

The recipe includes exact quantities, step-by-step cooking with times and heat levels, two variations (Spicy Miso Butter and Lemongrass-Lime Chicken), and three tips so the bowl stays rich, balanced and never soggy.

## Run

```bash
npx tsc main.ts --module nodenext --target es2022 --outDir dist
MAKEFUN_OUTPUT_DIR=./output node dist/main.js
cat output/recipe.txt
```

The program is deterministic: no network, no wall-clock, no randomness. It writes `recipe.txt` to `MAKEFUN_OUTPUT_DIR` (default `/output`).
