# PulseIQ

Academic machine-learning prototype for heart disease prediction on the real **UCI Cleveland Heart Disease** dataset (303 records). Educational and research demonstration only — not a diagnosis.

## Features
- **Overview** — dataset and held-out test summaries, live cohort scoring.
- **Live prediction** — 13 validated inputs, instant scoring, server-verified analysis, plain-language explanation, feature impact, CSV report.
- **Batch screening** — upload a CSV, validate per row, score in bulk, download results.
- **Model performance** — accuracy, precision, recall, F1, ROC-AUC, ROC curves and confusion matrices for four models.
- **Dataset explorer** — filter records, load one into the predictor, feature codebook.
- Email/password auth (Supabase), English / Español / हिन्दी, light/dark mode.

## Setup
```bash
npm install            # or bun install
cp .env.example .env   # fill in YOUR Supabase project values
```
Run `supabase/migrations/0001_create_profiles.sql` in your Supabase project's SQL editor (creates the `profiles` table, RLS policies and the signup trigger).

```bash
npm run dev     # http://localhost:3000
npm test
npm run build
```

## Retraining the model
```bash
pip install scikit-learn pandas
python3 scripts/train_model.py
npm test
```
Stratified 80/20 split (random_state 42); writes `src/data/*.json`.

## Data citation
Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1988). Heart Disease. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X (CC BY 4.0).
