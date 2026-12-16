# Monthly Book Reading — Standard Deviation Calculation

This repository demonstrates how to calculate **standard deviation** step by step in Microsoft Excel using basic arithmetic operations rather than built-in aggregate functions.

## Dataset

The dataset records the number of books read in one month by **8 learners** ($N = 8$):

`2, 4, 4, 4, 5, 5, 7, 9`

Open the Excel workbook in this repository to inspect the full learner-by-learner columns and formulas.

## Step-by-Step Manual Methodology

Instead of using a single built-in function, the Excel workbook breaks the calculation into explicit stages:

1. **Sum and Mean ($\mu$):** Add all values together and divide by the total number of learners ($N = 8$).

$$
\mu = \frac{2 + 4 + 4 + 4 + 5 + 5 + 7 + 9}{8} = \frac{40}{8} = 5
$$

2. **Deviation from the Mean ($X_i - \mu$):** Subtract the mean ($5$) from each learner's book count to measure how far each value sits above or below average. Positive and negative deviations sum to $0$.

3. **Squared Deviation ($(X_i - \mu)^2$):** Square each deviation so negative and positive differences do not cancel out (giving a sum of $32$).

4. **Variance ($\sigma^2$):** Divide the sum of squared deviations ($32$) by the total count ($N = 8$).

$$
\sigma^2 = \frac{32}{8} = 4
$$

5. **Standard Deviation ($\sigma$):** Take the square root of the variance to return to the original unit (books).

$$
\sigma = \sqrt{4} = 2
$$

## Interpretation

- **Mean = 5 books:** On average, a learner reads 5 books per month.
- **Standard Deviation = 2 books:** Individual reading counts typically vary by about 2 books above or below the 5-book average (most learners fall between 3 and 7 books).

