# pl-wingers-dribbling-2015-16
Python analysis of Premier League 2015/16 winger dribbling using StatsBomb open data: volume, success rate and chance creation.
# Premier League 2015/16: wide players' dribbling

How do wide players balance how often they dribble with how often it works?
My first end-to-end data project in Python, using StatsBomb's open event data.

## Data
- Source: StatsBomb open data, Premier League 2015/16 (380 matches), pulled with `statsbombpy`
- Event types kept: dribbles, passes, shots, starting XIs, substitutions, half ends
- Combined dataset: 396,637 events

## Method
1. Download all 380 matches in a loop, keeping only the event types needed. When the connection dropped partway through, the loop resumed from the last completed match instead of restarting.
2. Validate the data: totals checked against single-match results, plus an Excel pivot-table check on one match.
3. Define the comparison group before comparing: wide players only (Left/Right Wing and Left/Right Midfield), because central midfielders' dribbles are easier and inflate success rates.
4. Set a minimum of 50 attempts, so players with one or two dribbles don't top the table at 100%.

## Findings
- 13,721 dribbles in the season; 35 wide players with 50+ attempts
- Volume and efficiency pull in different directions: Hazard completed 73% of 64 attempts, Mahrez 56% of 209

![Dribbles attempted vs success rate, wide players](wingers_dribbling.png)

## Notes on the data
- StatsBomb uses full legal names (e.g. "David Josué Jiménez Silva"), so names need matching before joining with other sources such as Wyscout.
- Position labels follow the formation: most of Mahrez's dribbles are labelled "Right Midfield" in Leicester's 4-4-2, not "Right Wing".

## Next steps
- Minutes played from lineup and substitution events
- Per-90 figures with a minimum-minutes threshold

## How to run
Open `winger_dribbling_analysis.ipynb` in Google Colab and run the cells in order.
The download step saves the season to `pl_2015_16.pkl`, so it only needs to run once.

## Tools
Python (pandas, matplotlib, statsbombpy) · Google Colab · Excel · GitHub

## Data credit
Data: StatsBomb open data.
