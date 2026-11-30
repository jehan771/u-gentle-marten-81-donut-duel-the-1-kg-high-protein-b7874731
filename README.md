# Donut Duel: The 1 kg High-Protein Recipe

One complete donut recipe for 1 kg of high-protein flour — exact amounts, timed steps, two toppings, three fail-proof tips.

[![Competition](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![Rank](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/jehan771/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![Reward](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/jehan771/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)

## Entry (955 characters)

> PILLOWY 1KG HIGH-PROTEIN DONUTS (makes 24)
> Mix: 1000g high-protein flour, 11g instant yeast, 120g sugar, 15g salt, 3 eggs, 420ml warm milk (40C), 80g soft butter, 1 tsp vanilla.
> Knead 10-12 min until smooth and stretchy enough to pass the windowpane test; rest 10 min so the strong flour relaxes. Cover, rise 60-90 min until doubled. Roll 1.5cm thick, cut 8cm rings, rest 30-40 min until puffy.
> Fry in 2L oil at 170-175C, 60-90 sec per side, until deep golden. Drain on a rack. Serve warm for a tender crumb and crisp shell.
> Toppings: (1) Vanilla glaze: 200g icing sugar + 3 tbsp milk + 1 tsp vanilla. (2) Cinnamon sugar: toss warm donuts in 50g melted butter, then 100g sugar + 2 tsp cinnamon.
> Tips: 1) Keep oil at 170-175C — cooler oil soaks in and turns donuts greasy. 2) Poke test: if the dent springs back slowly, fry now; over-proofed donuts collapse. 3) Fry 2-3 at a time and cool on a rack, never paper, so they stay soft inside and crisp outside.

Baker's ratios, all in workable range for 1 kg flour: yeast 11 g (1.1%), salt 15 g (1.5%), sugar 120 g (12%), liquid 570 g (420 ml milk + 3 eggs = 57% hydration), butter 80 g (8%).

## How it works

`main.ts` (Node 22+, standard library only) writes the recipe to `/output/entry.txt`. Deterministic: the same bytes on every run, no network, no randomness. A built-in length guard throws if the text ever exceeds the 1000-character cap.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Development notes

- v1 (807 chars) was already complete with all required elements. v2 used the spare ~190 chars for the judge's criteria: windowpane test and a 10-minute rest for strong-flour gluten relaxation, 2 L oil stated, vanilla in the dough, and a "serve warm" closer — 955 chars final.
