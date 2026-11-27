# Predicting Patient No-Shows at a Dental Practice

**Raghav Gautam** · B.S. in Analytics, Franklin University (December 2026) · Columbus, Ohio

📄 [Resume (PDF)](resume.pdf) · 💼 [LinkedIn](LINKEDIN-URL)

This is my capstone project for the B.S. in Analytics program (Data 495, Fall 2026). I used real appointment data from a dental practice to predict which patients would miss their visit or cancel at the last minute, two days ahead, so the front desk could call them in time.

**Skills shown:** data cleaning, avoiding data leakage, exploratory data analysis, logistic regression, decision trees, random forest, gradient boosting, time-based validation, fairness checks, and turning results into a business recommendation

**Tools:** Python, pandas, scikit-learn, matplotlib, Jupyter

---

## The problem
Every appointment a patient misses, or cancels at the last minute, leaves an empty chair the practice usually can't fill. The practice estimated that about 20% of its appointments ended up as no-shows and wanted to cut that to 10%.

**My question:** 48 hours before an appointment, which patients are most likely to be a no-show?

## The data
- About 29,000 appointments for about 6,900 patients, from January 2024 to August 2026, pulled from the practice's scheduling system
- After cleaning: 20,076 appointments booked at least 48 hours ahead, with a 16.1% no-show rate
- A no-show = a missed visit, or a cancellation with less than 24 hours' notice

*The dataset is confidential patient data, so it is not shared here.*

## How I kept the results honest
- **Only used what the front desk knows two days ahead.** I used each patient's confirmation status from 48 hours before the visit and left out anything recorded after the visit (data leakage).
- **Tested on data the models never saw.** I trained on 2024 to 2025, chose settings using 2025, and tested once on 2026.
- **Compared to simple rules.** A model is only worth it if it beats what staff could do without one.

## What I found

![No-show rate by confirmation status](noshow_by_status.png)

- Day of the week and time of day barely mattered.
- Patients with past no-shows missed more often (14% with none, 25% with three or more).
- **The reminder response mattered most.** Patients who never replied missed about 3 times as often as patients who confirmed.

## Results

![No-shows reached by calls per day](calls_per_day.png)

- I compared four models. Logistic regression was the best on the 2025 validation year, and the stronger models were not clearly better, so I chose the simple model that can explain each prediction.
- **With 5 calls a day,** the model reached 37.1% of no-shows, compared to 26.8% for calling unconfirmed patients at random, using about the same number of calls.
- **At about 15 calls a day,** the model and the rule were about even per call.
- **With the 60 calls a day the front desk can actually make,** staff can reach every patient on the schedule, so the model is most useful on short-staffed days.

## Recommendation
Call every patient two days ahead, starting with those who haven't confirmed. On short-staffed days, use the model to decide who gets the calls. Then run a short trial to measure how many no-shows the calls actually prevent.

## Responsible use
- Insurance type affects the risk score, so Medicaid patients were flagged more often. A flag should only ever mean a reminder call, never a penalty like double-booking.
- I left out name-based estimates of gender and ethnicity.
- The data includes full ZIP codes and birth years, so I treated it as identifiable patient data and kept it private.

## What I learned
An honest result is more useful than an impressive one. Dropping data the front desk would never have, keeping a test year untouched, and comparing against simple rules made my numbers less dramatic, but much more likely to hold up in real life.

## Files
- [Presentation slides](DATA_495_Gautam_Project_Showcase.pptx)
- Presentation recording: RECORDING-LINK
- Final report: REPORT-LINK
