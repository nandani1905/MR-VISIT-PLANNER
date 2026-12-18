# MR Visit Planner and Insights

A simple web app for medical representatives (MRs) to plan doctor visits, record what happened, and learn from their own visit data.

**Live app:** https://YOUR-USERNAME.github.io/mr-visit-planner/

## The problem

Medical representatives meet many doctors every week. Most track visits in notebooks or chat messages, so it is hard to remember why a visit was planned, what the doctor said, or who needs a follow-up.

## What the app does

**Plan tab**
- Add each doctor visit with time, specialty, product and the reason for the meeting.
- Mark a visit as done and record the doctor's response (Interested, Neutral, Not interested), samples given, orders promised, next visit date and notes.
- Keep a list of upcoming plans and ideas, and mark them done.
- Pick any date to plan ahead or look back.

**Insights tab**
- KPIs: visits planned, completion rate, doctors met, samples, orders and interest rate.
- Charts: completed visits per day, visits by specialty, by product and by outcome.
- Key findings written automatically from the data, such as the most productive day.
- Doctor follow-up list: flags doctors with a follow-up due or no visit for 14 days.
- Export all data to CSV for Excel, Power BI or Python.

## Data analysis concepts used

- Data collection: structured visit records (date, doctor, specialty, product, outcome, samples, orders).
- Aggregation and grouping: counts and totals by day, specialty, product and doctor.
- KPIs: completion rate, interest rate, average orders per visit.
- Segmentation: grouping doctors by specialty and recency of visit.
- Simple insights: rule-based findings generated from the data.

## How to use

1. Open the live link on your phone or computer.
2. Add your visits for the day.
3. After each visit, tap **Mark done** and save the result.
4. Open the **Insights** tab to see your numbers.
5. On a phone, use **Add to Home Screen** to open it like an app.

## Privacy

All data is stored only in your own browser (localStorage) for 90 days. Nothing is sent to a server. Please do not enter private patient information.

## Built with

HTML, CSS and JavaScript in a single file. No libraries or backend.

## Future ideas

- Sync data across devices with a database.
- Monthly sales target tracking.
- Map view and route planning for the day.
- Team dashboard for managers.

## Author

Your name here
