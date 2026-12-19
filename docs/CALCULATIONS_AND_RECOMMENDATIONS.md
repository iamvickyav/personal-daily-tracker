# Tracker calculations and daily recommendations

This document describes the calculations implemented by the app. Examples are illustrative. All times use the device's local time.

## Existing calculations

### Sleep duration
- Sleep belongs to the **wake-up date**.
- The app pairs the sleep time recorded on the previous calendar date with the wake time on the selected date.
- The sleep record's next-day flag determines whether the sleep time is on the same or following calendar date.
- Duration is accepted only when both times exist and the result is greater than zero and no more than 24 hours.
- Missing or invalid pairs are excluded from averages; they are not treated as zero.

Example: sleep at 11:00 PM on 18 Dec and wake at 6:00 AM on 19 Dec = 7 hours, attributed to 19 Dec.

### Sleep insight metrics
- Average duration = sum of valid night durations / number of valid nights.
- Below-7h and below-6h counts use strict less-than comparisons.
- Shortest night is the minimum valid duration in the selected range.
- Earliest/latest sleep start are the earliest/latest clock times among valid nights.
- The selected Insights range is 7, 30 or 90 completed calendar dates, ending the day before the dashboard's selected date. The daily breakdown shows each date's first Breakfast and last Snack/Dinner.

Example: 6h, 7h and 8h = 7h average; one night below 7h and none below 6h.

### Meal timing insights
- For each date, the first-meal recommendation uses the earliest timed entry explicitly typed **Breakfast**. Snacks, drinks and other meal types are not treated as breakfast.
- The last-meal recommendation uses the latest timed entry categorised as **Snack** or **Dinner**. Other types, including Drinks, are excluded from this recommendation.
- Average first/last time averages one daily value per date, not every meal entry.
- Average eating window is the average of daily (last intake - first intake), for dates with at least two timed entries.
- Late-entry counts count individual entries at/after 9 PM and 10 PM.
- Latest intake is the latest clock time among recorded entries.
- Only logged entries are considered. Missing entries do not imply a skipped meal.
- The current insight's clock-time average is an arithmetic average of minutes after midnight; it is not circular across midnight.

Example: first times 9:00, 10:00 and 11:00 AM average to 10:00 AM. A date with first intake 8:00 AM and last intake 8:30 PM has a 12h 30m eating window.

### Food balance and source
- Every food/drink entry is counted as Healthy, Unhealthy or Neutral using its saved label.
- Shares use all logged food/drink entries as denominator.
- Outside entries are counted by source; Outside share = Outside entries / all entries.
- Older entries without a health label default to Neutral.
- These are self-entered labels, not a nutritional assessment.

Example: 10 entries with 3 Healthy, 2 Unhealthy and 5 Neutral = 30%, 20% and 50%.

### Activities and mood
- Activity counts include dates where the activity is explicitly recorded as done.
- Mood distribution includes only dates with an explicitly saved Good, Average or Bad value.
- Missing records are not treated as negative mood or as zero activity.

Example: walking on 3 of 7 dates is 3/7. Two mood records across 7 dates means mood recorded on 2/7 dates; the other five are unknown.

## Daily goals and home-page recommendations

### Configurable goals
Goals are stored in the app's existing data record and therefore travel with a normal app backup:
- First meal time (default 10:00 AM)
- Last meal time (default 10:00 PM)
- Sleep duration (default 7 hours)

The home page recommendations use the seven completed calendar dates immediately before the selected date. The selected date itself is excluded from the baseline. Changing the dashboard date recalculates the baseline and shows actual records for that selected date. Insights date ranges also end on the most recent completed date (yesterday), so the Insights 7-day meal averages and the home-page 7-day averages use the same seven dates when the dashboard is set to today.

### First and last meal recovery calculation
The goal is to make the **next rolling seven-day average** meet or move toward the configured time goal.

The seven-day average is calculated from available daily first/last times in the previous seven calendar dates. Dates without a qualifying timed entry are excluded. First meal means the earliest entry typed **Breakfast** on that date; it does not mean the earliest food or drink of any type. If a date has no timed Breakfast entry, that date is excluded from the first-meal average. Last meal means the latest timed entry categorised as Snack or Dinner; Drinks and other types are excluded.

The suggested target for the selected date uses a gradual 30-minute adjustment rather than trying to erase the full seven-day deviation in one day. The Today line shows the actual first Breakfast / last Snack-or-Dinner time recorded on the selected date and its deviation from the configured goal. For sleep, it shows the previous calendar date's sleep time, the selected date's wake-up time, the calculated duration and its deviation from the sleep goal. If the required actual records are incomplete, the actual value is shown as Not recorded.

- If the seven-day average is later than the configured goal, recommend 30 minutes earlier, but never earlier than the goal.
- If the average is already at or earlier than the goal, maintain that average rather than pushing the time later.
- If there is no usable average, show the configured daily goal.

Example: first-meal goal 10:00 AM and six-day breakfast average 11:30 AM = recommend 11:00 AM today, not 8:30 AM. If the average is 9:30 AM, maintain 9:30 AM.

### Sleep recovery calculation
For seven complete prior sleep durations:

`todayTarget = 7 * dailySleepGoal - sum(previousSevenSleepMinutes)`

- The target is never below the normal daily sleep goal.
- The target is capped at 9 hours for one night.
- If the raw calculation exceeds 9 hours, the home page explicitly says the deficit should be improved over several nights, not repaid at once.
- If fewer than seven complete sleep durations are available, the app recommends the normal daily sleep goal; it does not treat missing nights as zero.

Example: goal 7h and six prior nights of 4h each = 24h recorded. The raw calculation asks for 25h tonight, but the app caps the recommendation at 9h. It does not ask the user to sleep 25 hours.

### Progress indicators
- Meal-time deviation is calculated using numeric clock minutes and shown as a percentage of a 120-minute display scale. It is a visual deviation indicator, not a biological or health score.
- Sleep shows average sleep as a percentage of the configured daily goal, capped at 100%.
- A missing baseline is shown as missing data rather than a fabricated percentage.

### Important limitations
- Recommendations are based only on recorded data. They cannot infer unlogged meals or sleep.
- The meal-time recommendation is a gradual 30-minute adjustment from the previous seven-day average, not a seven-day deficit repayment calculation.
- The meal-time arithmetic treats clock times as minutes after midnight. Data spanning midnight can make a simple average misleading; this should be upgraded to a circular/overnight-aware calculation before relying on such cases.
- These recommendations are behaviour prompts, not medical advice. They do not diagnose sleep debt or prescribe a medical sleep duration.
- The bounds (8:30 AM first meal, 8:30 PM last meal, 9 hours sleep) are conservative product rules and should be revisited if the user changes them.
