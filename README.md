# Sale ends in 5 minutes. Or does it?

What 1,818 tricks in online shops reveal

"Only 2 left!", "Sale ends in 5 minutes", "Anna just bought this". These tricks are called dark patterns. I used SQL to find out how common they are in online shops and how often they are not true.

![Tricks by how often they were found and how often they are deceptive](tricks.png)

## What I found

About one in nine shops (11.1% of 11,266) uses at least one trick. The most common one is the low-stock message, but countdown timers are deceptive much more often: about 40% of them, compared to about 3% of low-stock messages.

At checkout, 23 of the 24 countdown timers were deceptive. On product pages it was one in three.

![Tricks are deceptive more often closer to payment](places.png)

Bigger shops use tricks more often (18.9%) than small ones (10.3%). Food and clothing shops use them about twice as often as shops with electronics.

![Food and clothing shops use tricks twice as often as electronics](categories.png)

## Files

- `dark_patterns_sql.ipynb`: all the SQL queries and charts
- `report.pdf`: report with the results and limitations

## Data

The data comes from Mathur et al. (2019), [Dark Patterns at Scale](https://doi.org/10.1145/3359183), and is available in [their repository](https://github.com/aruneshmathur/dark-patterns). It is not included here. To run the notebook, download these three files and put them in the same folder:

- `data/final-dark-patterns/dark-patterns.csv`
- `data/final-dark-patterns/dark-patterns-ranked.csv`
- `data/alexa-shopping-websites/top-shopping-websites.csv`

The study describes a check for deception only for timers, activity notifications and low-stock messages, so a zero for the other types does not prove that they are honest.

## Tools

SQL (SQLite), Python (pandas, matplotlib), Jupyter Notebook
