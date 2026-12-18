# Pokémon Card Grading Premium (GX Era)

Cheap cards show huge percentage gains from grading, but the dollar gain is small. A card's ungraded price is the best predictor of its grading premium, and whether the Pokémon is popular barely matters.

## Question
How much more is a Pokémon card worth after it is graded, does the Pokémon's popularity change that premium, and what best predicts it?

## Why it matters
Grading a card costs money, so collectors and sellers want to know when it is worth it. Percentage increases can be misleading for cheap cards, so this project looks at the premium in several ways to see what actually drives it.

## Data
- [Pokémon PriceCharting dataset](https://www.kaggle.com/datasets/zeynepcahan/pokemon-pricecharting) on Kaggle: monthly ungraded ("used") and graded prices for individual cards, plus a flag for popular Pokémon, from 2020-12-31 to 2025-10-31
- Cards with a missing or zero used or graded price were removed
- The CSV is not included in this repository. The notebook downloads it with `kagglehub`. Check the dataset's license on Kaggle before reusing it.

## Method
- Measured the grading premium first as a percent increase, then as **log(graded price / used price)**, because a percent increase makes cheap cards look huge. For example, a $5 card going to $25 is +400% but only $20 more.
- Compared popular and non-popular Pokémon by date, using both means and medians, and checked unusual cards in 2021–2023 as a possible cause of a gap between the groups.
- Compared the premium across price groups and years, and looked at the dollar premium as well as the ratio.
- Ignored cards priced above $400 in some plots, since about 99% of the data is below that.
- Built models to predict the log premium from used price, popularity and year, comparing:
  1. Linear regression on used price and popularity
  2. Linear regression with the price logged
  3. The same model, split by card so test cards were never seen during training
  4. The same split with year added, using all years
  5. A random forest on the same data as model 4

## Findings
- **Percent increase misleads for cheap cards.** For cards under $50, grading adds only about $13–15, so the huge percentages mostly come from the small starting price.
- **Cheaper cards have a much higher premium.** Between 2021 and 2023, cards under $10 were worth about 5x more after grading, while cards over $100 were worth about 1.4–1.6x more. Expensive cards still gain the most dollars.
- **The premium has been falling.** Cards under $10 went from about 7.1x in 2021 to about 4.0x in 2025, and cards over $100 went from about 1.6x to 1.1x.
- **Popularity barely matters.** The medians are close (about 2.33x for non-popular and 2.17x for popular cards). The first gap between the groups came from skewed averages, and by 2025 the median lines are almost the same.
- **Model results:**

| Model | R² | Mean absolute error (log) |
|---|---|---|
| Linear, price only | about 0.23 | about 0.48 |
| Linear, price logged | about 0.61 | about 0.33 |
| Linear, split by card | about 0.70 | about 0.30 |
| Linear, split by card, with year | about 0.72 | about 0.28 |
| Random forest | about 0.80 | about 0.22 |

- Each doubling of used price lowers the graded/used ratio to about 0.74 of what it was. The premium falls about 10% per year. In the random forest, popularity was less than 1% of the importance.

## Limitations
- Popularity comes from a flag in the dataset, and I did not check how it was defined.
- The dataset has used and graded prices for each card, but I did not check which grades the graded price covers.
- Cards over $400 were excluded from some plots and the largest and smallest premiums are hard to predict, since the models tend to under-predict them.
- The train and test sets share the same time period, so the models are not tested on future prices.
- These are patterns in past prices and show association, not causation. Card condition, centering and demand can also affect prices.

## How to run
1. Install: `pip install kagglehub pandas numpy matplotlib seaborn scikit-learn`
2. Open the notebook and run all cells. `kagglehub` downloads the data automatically, and you may be asked to log in to Kaggle.
