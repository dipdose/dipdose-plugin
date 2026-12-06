---
name: how-much-chlorine-to-add
description: Works out how much chlorine to add to a pool or hot tub with the DipDose connector - to bring free chlorine up from today's reading (pool_chemical_dose) or to shock a pool (pool_shock_dose) - for the water's size and the chlorine the person has, and gives the amount with the page's safety lines. Use when someone asks how much chlorine, liquid chlorine, bleach or shock to add.
---

# How much chlorine to add

This skill works only through the DipDose connector that comes with this plugin. Its tools are `pool_chemical_dose`,
`pool_shock_dose`, `water_test_plan` and `pool_volume`. There is no sign-in.

## 1. Ask for what the dose needs

- A pool or a hot tub (`water`: `pool` or `hot_tub`).
- How much water it holds (`volume`, with `volume_unit` `gallons` or `litres`). If the person does not know a pool's
  size, call `pool_volume` with its `shape`, its `length` and `width` or its `diameter`, its depth (`depth_shallow`,
  `depth_deep`) and `units`, and use the answer's volume. A hot tub's size is in its manual.
- Today's free chlorine reading, as the test shows it, and the stabilizer (CYA) if it was tested.
- The chlorine they have, as `product`: `liquid_chlorine_10` or `liquid_chlorine_12_5` (liquid chlorine 10% or
  12.5%), `bleach_6` or `bleach_8_25` (household bleach 6% or 8.25%), `cal_hypo_65` or `cal_hypo_73` (cal-hypo 65% or
  73%), `dichlor_56` (dichlor granules 56%). If they are not sure, leave `product` out: the tool uses the usual one and
  names it.

Never guess a reading the person did not give.

## 2. Pick the tool

- To bring free chlorine up to its good range (everyday care, a pool or a hot tub): call `pool_chemical_dose` with
  `reading` `free_chlorine`, `current` (today's reading), `water`, `volume`, `volume_unit` and `product`. Leave
  `target` out: the tool aims for the middle of the good range and says so.
- To shock a pool (the person asks to shock it): call `pool_shock_dose` with `chlorine` (today's free chlorine),
  `stabilizer` if tested, `volume`, `volume_unit` and `product`. It works out the shock level from the stabilizer and
  says it.

If the person gives a whole test (pH, alkalinity and more), call `water_test_plan` instead, so the steps come in the
tool's order.

## 3. Give its answer as written

- The amount, exactly as the tool gives it, and every line under it word for word: a dose split in two halves, how to
  add it, "Wait at least 30 minutes between acid and chlorine — never mix them." and "Always follow the product label
  if it says something different."
- What else the dose changes, if the tool says so (for example salt or stabilizer).
- End with the link the answer gives, where the calculator shows the same answer.

If the tool refuses a reading or a product, give its words as they are written and ask again. Never change an amount,
round it, convert it or work one out yourself: for another unit, call the tool again with `volume_unit`.

## What this skill does not do

It never says whether the water is fine to swim in (the check-my-water-test skill gives the test's own answer), never
names a brand or a place to get one, and never suggests buying anything.
