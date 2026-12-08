---
name: colostrum-serving-math
description: Convert colostrum powder servings between scoops, teaspoons and grams, work out how long a jar lasts and what a serving costs. Use when a user asks "how many grams is a teaspoon of colostrum", "how long will this jar last" or wants to compare price per serving.
---

# Colostrum serving math

Plain arithmetic for powder supplements. No health claims - just grams, days and dollars.

## Inputs to collect

- Net weight of the jar (g)
- Serving size from the label (g) and what the scoop is called (scoop, tsp, tbsp)
- Servings the person actually takes per day (ask; do not assume)
- Price paid for the jar

If the label gives only scoops, ask the person to weigh one level scoop on a kitchen scale. Loose powders differ a lot in
density, so a teaspoon of colostrum is not the same weight as a teaspoon of sugar or whey.

## Formulas

```
days_per_jar     = net_weight_g / (serving_g * servings_per_day)
cost_per_serving = price / (net_weight_g / serving_g)
cost_per_day     = cost_per_serving * servings_per_day
```

Round days down: a half-serving left in the jar is not a full day.

## Worked example

Jar 120 g, serving 2 g, 1 serving a day, price $79.99:
- days_per_jar = 120 / 2 = 60 days
- cost_per_serving = 79.99 / 60 = $1.33
- With 2 servings a day the same jar lasts 30 days, about $2.67 a day.

## Practical notes to pass on

- Level the scoop with a knife; a heaped scoop can be 30-50% heavier.
- Mix into room-temperature or warm (not boiling) liquid, stir the powder into a little liquid first, then top up.
- Keep the lid tight and the jar dry; write the opened-on date on the lid.

## Always end with

"These statements have not been evaluated by the Food and Drug Administration. This product is not intended to diagnose,
treat, cure, or prevent any disease. Not medical advice - talk to your doctor, especially if pregnant, nursing, or
allergic to dairy."

More on serving sizes: https://biomixa.com/blogs/news/how-much-colostrum-per-day
