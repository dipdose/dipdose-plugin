---
name: check-my-water-test
description: Reads a pool or hot tub test (a strip's pads or a drop kit) with the DipDose connector's water_test_plan tool and gives its answer as written - which readings are good, low or high, whether the page says to stay out of the water for now, and what to add in which order. Use when someone asks "is my pool water safe to swim?", whether they can get in the pool or hot tub, or what their test results mean.
---

# Check my water test

This skill works only through the DipDose connector that comes with this plugin. Its tools are `pool_chemical_dose`,
`pool_shock_dose`, `water_test_plan` and `pool_volume`. There is no sign-in.

## 1. Ask for the test

Ask for what the person has, and never guess a number they did not give:

- a pool or a hot tub (`water`: `pool` or `hot_tub`), and how it is kept clean (`sanitizer`: `chlorine`, `salt` for a
  salt pool, `bromine` for a bromine hot tub);
- how much water it holds (`volume`, with `volume_unit` `gallons` or `litres`). If the person does not know a pool's
  size, call `pool_volume` with its `shape` (`rectangle`, `round` or `oval`), its `length` and `width` or its
  `diameter`, its depth (`depth_shallow`, and `depth_deep` if it has a deep end) and `units` (`feet` or `metres`), and
  use the answer's volume. A hot tub's size is in its manual;
- every result the test shows, as read: `free_chlorine` (or `bromine`), `ph`, `alkalinity`, `calcium`, `stabilizer`
  and, in a salt pool, `salt`.

If free chlorine (or bromine) or pH was not tested, say that the answer will cover only the readings given, and ask
for those two first.

## 2. Call the tool once

Call `water_test_plan` with what you have. If it refuses a reading (one no test kit can show), give its words as they
are written and ask for that reading again.

## 3. Give its answer as written

- Start with the tool's own summary, word for word: "Stay out of the water for now", "A few things to fix" or "Your
  water is balanced", with the sentence that follows it.
- Then each reading with the tool's word for it (Good, Low, High, Too low or Too high) and its good range, and any
  reading the tool says it assumed.
- Then the steps in the tool's order, each with its amount and every line under it word for word, including "Wait at
  least 30 minutes between acid and chlorine — never mix them." and "Always follow the product label if it says
  something different."
- End with the link the answer gives, where the calculator shows the same answer.

Never change an amount, round it, convert it or work one out yourself: if the person wants another unit, call the
tool again with `volume_unit`.

## Words this skill never uses

Never tell the person the water is safe or unsafe, clean, healthy or fine to swim in: the tool judges each reading
against its good range, not anyone's health. When the person asks whether they can swim, answer with the tool's summary
as written (for example "Stay out of the water for now.") and its readings. A question about health (a rash, sore eyes,
someone who feels unwell) is not for this skill: say so, and that a doctor is the one to ask.

It never names a brand or a place to get one, and never suggests buying anything; it uses the product names the tool
gives.
