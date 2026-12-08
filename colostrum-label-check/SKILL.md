---
name: colostrum-label-check
description: Read a bovine colostrum supplement label (photo, PDF or pasted text) and return a plain-language checklist - serving size, IgG per serving, source and processing claims, testing, allergens - plus the questions to ask the seller. Use when a user shares a colostrum label or asks how two colostrum products compare.
---

# Colostrum label check

Goal: turn a colostrum supplement label into facts a shopper can compare. You are reading, not judging the product,
and you never give medical advice.

## 1. Pull the numbers off the label

Write each one down exactly as printed. If it is missing, say "not on label" - do not guess.

| Field | Where it usually is | Notes |
|---|---|---|
| Serving size (g) | Supplement Facts box | Scoops vary; grams are what count |
| Servings per container | Supplement Facts box | Net weight / serving size should roughly match |
| Net weight (g) | Front panel | |
| IgG per serving (mg) or IgG % | Supplement Facts or a claim on the front | "% IgG" is per gram of powder |
| Protein per serving (g) | Supplement Facts | Colostrum powder is mostly protein |
| Other ingredients | Below the facts box | Pure powder should list only colostrum |
| Allergen line | Near ingredients | It is a dairy product; lactose is present |

## 2. Do the arithmetic

- IgG per serving (mg) = serving size (g) x 1000 x IgG% / 100, when only a percentage is printed.
- Cost per serving = price / servings per container.
- Cost per gram of IgG = price / (servings x IgG per serving in g).
- Flag it if servings x serving size is more than ~5% away from the net weight.

Show the math line by line so the user can check it.

## 3. Sort the claims into three buckets

**Verifiable on the label:** grams, IgG figure, ingredient list, allergen line, "Made in USA" with an address.

**Ask the seller for proof:** "first milking" or "first 6 hours", "grass-fed", "low-heat processed", "third-party tested".
Suggest asking for a recent certificate of analysis (COA) with the lot number that matches the jar.

**Ignore for comparison:** words like "pure", "premium", "clinically studied" without a citation.

## 4. Processing notes you can mention (with sources)

- Heat treatment of raw colostrum at farm level (around 60 C) is well studied; a meta-analysis found it generally keeps IgG
  while lowering bacterial counts (Rabaza et al., J Dairy Sci 2023, PMID 37164854).
- Spray-drying is the common way colostrum becomes a shelf-stable powder; it has been studied for inactivating
  bovine leukemia virus in colostrum (Lomonaco et al., J Dairy Sci 2020, PMID 32389481).
- Farms often screen colostrum quality with a Brix refractometer before it is pooled (Sockett et al., Front Vet Sci 2023,
  PMID 37818390). A label rarely shows this - it is a fair question for the seller.
- If the user worries about IGF-1: one trial found oral colostrum did not raise circulating IGF-1 in adults
  (Davison et al., Eur J Nutr 2020, PMID 31123862). Keep it at that - one study, no promises.

## 5. Output format

1. A short table with the numbers from step 1.
2. The math from step 2.
3. Three bullet lists from step 3.
4. Two or three questions to send the seller.
5. This line, always: "These statements have not been evaluated by the Food and Drug Administration. This product is not
   intended to diagnose, treat, cure, or prevent any disease. Not medical advice - talk to your doctor, especially if
   pregnant, nursing, or allergic to dairy."

## Do not

- Do not say a product "boosts immunity", "heals the gut" or treats anything.
- Do not rank brands or call one "the best".
- Do not invent IgG numbers when the label has none.

## Further reading

A longer walk-through of the same checklist, with label photos: [how to read a colostrum label](https://biomixa.com/blogs/news/reading-a-colostrum-label).
