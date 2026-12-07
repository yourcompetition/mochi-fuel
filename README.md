# Mochi Fuel

An iPhone-friendly calorie, macro and weight tracker with a coach called Mochi. Pick fat loss, maintenance or muscle gain, and it works out how much to eat with the formulas sports dietitians use.

**Open it:** https://yourcompetition.github.io/mochi-fuel/

On iPhone, open the link in Safari, tap **Share**, then **Add to Home Screen**. It opens full screen like an app and works offline.

## What it does

- **Targets:** daily calories, protein, carbs, fat, fibre, water and steps from your age, height, weight, activity and goal.
- **Food log:** about 830 foods, including 728 Indian dishes with real portions (katori, plate, idli). Search understands Hinglish (chole, dahi, aloo). Enter servings or grams, or type your own numbers.
- **Raw ingredients by weight:** 40 raw foods per 100 g, such as raw chicken, mutton, rohu, rice, atta, dals, millets and poha. Weigh them before cooking and log the grams. Search "raw" to see them all.
- **Weight:** daily weigh-ins, a smoothed trend line, weekly rate and an estimate of weeks to your goal.
- **Measured burn:** after about 2 weeks of logging, it compares what you ate with how your weight moved to estimate your real daily burn.
- **Daily habits:** protein, calories, weigh-in, steps, training, sleep and water.
- **Light and dark mode**, pastel bento tiles and gentle animations (off when Reduce Motion is on).

Your log stays on your device, in the browser's storage. Use **Profile → Copy backup** to save it or move it to another device.

## How the numbers are worked out

| | Method |
|---|---|
| Resting burn (BMR) | Mifflin–St Jeor; Katch–McArdle if you enter a measured body fat % |
| Daily burn (TDEE) | BMR × activity factor (1.2 to 1.9) |
| Deficit or surplus | Chosen pace (% of body weight a week) × 7,700 kcal per kg ÷ 7 |
| Minimum | 1,500 kcal (men) or 1,200 kcal (women) |
| Protein | 2.2 g/kg to lose, 1.6 to maintain, 2.0 to gain, on a reference weight capped for higher BMIs |
| Fat | 25% of calories, at least 0.6 g/kg |
| Carbs | The calories left over |
| Fibre | 14 g per 1,000 kcal |

The app's Plan tab shows the working for your own numbers and links each source.

## Food data

- **Indian dishes:** derived from the [Indian Nutrient Databank (INDB)](https://github.com/lindsayjaacks/Indian-Nutrient-Databank-INDB-), which is built on the ICMR-NIN Indian Food Composition Tables. Entries whose values didn't add up (for example, all the frying oil counted, or raw weights) were left out.
- **Raw rice, atta, dals, millets, poha, rohu and catla:** [Indian Food Composition Tables 2017](https://github.com/ifct2017) (ICMR-NIN). Energy is converted from kJ, and carbs include fibre so they match the USDA figures.
- **Raw chicken, mutton, fish, eggs, flours, whole pulses and vegetables:** [USDA FoodData Central](https://fdc.nal.usda.gov/) (SR Legacy).
- **Basics, fruit, nuts and fried snacks (samosa, puri, medu vada):** [USDA FoodData Central](https://fdc.nal.usda.gov/).
- **Milk, whey, paneer, soya chunks and protein bars:** typical Indian pack labels.

Restaurant and fried food often has more oil than any database shows.

Estimates, not medical advice. If you're under 18, pregnant or breastfeeding, have a medical condition, or have a history of disordered eating, talk to a doctor before dieting.
