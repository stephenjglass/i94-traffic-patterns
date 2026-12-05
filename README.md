# When does I-94 traffic break its routine?

Group project for DSA8003 (MSc Data Analytics, Queen's University Belfast), Sep–Dec 2026. Five-person team; this repo holds my part, the calendar and holiday analysis.

![Average hourly traffic on I-94 by day type: weekdays have morning and evening rush-hour peaks, weekends and holidays a single midday hump](daily_profiles.png)

*Each thin line is one day; thick lines are the average for each day type.*

## The question

Traffic on a major road follows the calendar: rush hours on workdays, a slower midday hump at weekends. We asked what kinds of day exist, whether it's the calendar or the weather that separates them, and which days break the pattern.

## Data

[Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) (UCI): hourly westbound traffic and weather on I-94, Minnesota, Oct 2012 – Sep 2018, with US public holidays. The 48,204 hourly rows become 1,214 complete days, each a profile of 24 hourly counts. A 1,446-day set (allowing up to two missing hours) is used as a check. The notebook downloads the data itself.

## What the group found

- **Three kinds of day:** workday (817 days), Saturday-like (208) and Sunday / holiday (189). K-means and DBSCAN agree closely (ARI 0.90 on raw counts, 1.00 on shape).
- **The calendar, not the weather, decides the pattern:** Cramér's V of 0.81 for day type against 0.06 for weather.
- **Unusual days are real events:** comparing each day with others of the same calendar type finds 5 of 6 verified events (road closures, storms). Most flagged days match a known event, with no sign of sensor faults.

## My part: calendar and holiday analysis

- **Day types:** tested different calendar groupings against the traffic clusters and settled on four (weekday, Saturday, Sunday, holiday). These put 92.5% of days in their usual cluster, matching day-of-week + holiday with half the categories. Merging Saturday and Sunday drops this to 84.6%.
- **Calendar vs weather:** chi-square tests and Cramér's V for each factor against the clusters (day type 0.81, day of week 0.79, month 0.10, season 0.07, weather 0.06).
- **Prediction:** a logistic regression on day of week and a holiday flag predicts a day's cluster for 91% of held-out days, against 67% for always guessing the most common cluster.
- **Saturday vs Sunday:** they differ in volume (Sunday about 13% lower), not shape (hourly shares within 1.2 percentage points), which is why only the raw-volume clustering separates them.
- **Days that don't fit:** busy summer Sundays, quiet Saturdays, the Feb 2014 snowstorm (48% below a typical Friday), and holidays that behave like workdays (Columbus Day, Veterans Day).
- **Robustness:** results unchanged on the 1,446-day set (Cramér's V 0.81 vs 0.80).

I also set up the project and merged the five members' notebooks into one reproducible notebook, with each section credited to its author.

The group's poster is in `poster.pdf`.

The notebook reproduces my teammates' clustering and weather groups (credited in the cells) because my analysis builds on them.

## Tools

Python (pandas, NumPy, scikit-learn, SciPy, statsmodels, matplotlib, seaborn), Jupyter.

## Team

Ashwanth Subramanian, Ishit Maheshbhai Patel, Mateusz Borodziuk, Stephen Glass, Yuantai Wan.
