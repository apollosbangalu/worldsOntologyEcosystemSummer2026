# AI Run 4 — Response

With the complete clue set, running `day4_reasoner.py` against `zebra-apollos.ttl` returns
exactly one model (down from 300 at Round 3), i.e. a fully forced, unique assignment:

| House | Nationality | Color | Brand | Pet | Drink |
|---|---|---|---|---|---|
| 1 | Norwegian | Yellow | Kools | Fox | Water |
| 2 | Ukrainian | Blue | Chesterfields | Horse | Tea |
| 3 | Englishman | Red | Old Gold | Snails | Milk |
| 4 | Spaniard | Ivory | Lucky Strike | Dog | Orange Juice |
| 5 | Japanese | Green | Parliaments | Zebra | Coffee |

**Answer: the Japanese resident owns the zebra.**

**Reasoning:** this is now a deductive conclusion, not an abductive guess -- with all 14
clues asserted plus the closure/cardinality scaffold, exactly one assignment of all 25
attribute-to-house pairings satisfies every constraint simultaneously. This matches the
elimination chain built up across the earlier three runs: the Spaniard was ruled out at
Round 1 (dog owner), and the remaining structure (Norwegian in House 1, drinking water by
elimination once milk/coffee/tea/orange-juice are placed; Englishman in the milk house
per Old-Gold/snails and the red/coffee-green exclusions; etc.) leaves the Japanese
resident, in the green house with coffee, as the only remaining consistent slot for the
zebra.

**Confidence:** maximal -- this is not a probabilistic guess, it is the single model that
satisfies every asserted axiom; the solver's uniqueness check (1 model out of the earlier
300) is the formal guarantee of this, equivalent to what HermiT would report as an
inferred (yellow-highlighted) individual-class assertion in Protégé.
