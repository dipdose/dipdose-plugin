# DipDose

Two skills that answer pool and hot tub questions with [DipDose](https://dipdose.com)'s pool calculators:

- **Check my water test**: every result of a pool or hot tub test at once (a strip's pads or a drop kit): which are
  good, low or high, whether to stay out of the water for now, and what to add, in order.
- **How much chlorine to add**: the amount of liquid chlorine, bleach, cal-hypo or dichlor that brings free chlorine up
  to its good range, or shocks a pool, for the water's size and the chlorine you have.

Each answer is the calculator's own, word for word, with its safety lines and a link to the page that shows the
working. A reading no test kit can show is refused in words, never turned into a dose.

## What it runs, sends and fetches

The plugin is the two skills and a reference to DipDose's connector, `https://dipdose.com/api/mcp` (the connector
described at https://dipdose.com/connector). Nothing else runs and nothing is sent anywhere else. The skills use the
connector's four tools:

- `pool_chemical_dose`: how much of one chemical moves one reading from today's number to its target.
- `pool_shock_dose`: how much chlorine shocks a pool to the level its stabilizer sets.
- `water_test_plan`: what a whole test says, and the steps to fix it in order, each with its amount.
- `pool_volume`: how many gallons (or litres) a rectangle, round or oval pool holds.

The tools receive only what you give them: the water's size, your readings and the chlorine you have. There is no
sign-in. DipDose notes that a calculator ran, whether it answered and the assistant's name; the note keeps neither your
question nor your pool's size or readings (https://dipdose.com/privacy).

## Install in Claude Code

```
/plugin marketplace add dipdose/dipdose-plugin
/plugin install dipdose@dipdose
```

Help: https://dipdose.com/support · support@dipdose.com · Privacy: https://dipdose.com/privacy · Terms:
https://dipdose.com/terms

The product label always wins: if it says something different, follow the label.
