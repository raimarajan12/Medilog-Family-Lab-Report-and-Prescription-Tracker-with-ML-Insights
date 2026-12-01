# Medilog-Family-Lab-Report-and-Prescription-Tracker-with-ML-Insights


A private, local-first family health tracker. Keep lab reports and prescriptions per family member, see trends, compare reports, track medicines and reminders, and look up standard values for any test.

Everything runs in the browser. Data is stored only in the browser's local storage and never leaves the device.

Features
Family members with age and sex
Paste report text, standardise test names (Hb, Hgb, Haemoglobin), and confirm values before saving
Timeline per test with severity tiers, range bar, and a 3-month trend forecast
Compare any two report dates
Prescription checklists: tests tick off when reports arrive, medicines have a purchased tick
Reminders for follow-ups, medicines, tests and rechecks, each dismissible
Standard values and test guide (what it is for, what each value means, fasting needs)
Light and dark mode, and a 1-minute guide
ML in the browser (no server)
Name matching: character trigram TF-IDF with cosine similarity, used as a fallback for names the dictionary does not know
Trend forecast: least-squares regression with R²
Personal anomaly check: robust z-score (median and MAD) against the person's own history
Model lab page: benchmarks the name matcher with seeded typos and backtests the forecast against a "repeat last value" baseline
Run it

Open index.html in a browser. To host free: GitHub repo, Settings, Pages, deploy from the main branch.

Limits
Reference ranges are typical adult values and are not yet cited. Verify against published sources before relying on them.
Report text is pasted, with no OCR for photos or PDFs yet.
It organises and explains. It never diagnoses.
