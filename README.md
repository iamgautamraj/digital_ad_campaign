# Digital Ad Campaign: Conversion Prediction & Spend Optimization

Analysis of 8,000 customer-level digital marketing records to identify what actually drives conversion and where ad spend is being used inefficiently.

**Dataset:** [Predict Conversion in Digital Marketing (Kaggle)](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) — demographics, campaign channel/type, ad spend, CTR/conversion rate, and on-site engagement metrics for 8,000 customers.

**Tools:** Python, Pandas, Scikit-learn (Random Forest), Matplotlib/Seaborn.

## Key Findings

- **Channel choice barely matters.** All 5 channels (Email, Social Media, SEO, PPC, Referral) convert within an 86-88% band, with nearly flat spend efficiency (~0.17-0.18 conversions per $1K).
- **Campaign type matters a lot.** "Conversion"-type campaigns convert at 93.4% and deliver ~12% more conversions per $1K spent than Awareness campaigns (0.188 vs 0.169 conversions/$1K) — the clearest efficiency gap in the data.
- **A Random Forest classifier predicting conversion achieves ROC-AUC of 0.80.** The strongest predictors are all behavioral engagement signals — Time on Site, Pages per Visit, Click-Through Rate, Ad Spend, and Previous Purchases — not demographics, channel, or campaign type (both rank in the bottom 2 features by importance).
- **On-site engagement threshold effect:** customers with above-median Time-on-Site *and* Pages-per-Visit convert at 92.9%, vs 85.9% for less-engaged customers — a 7-point gap driven purely by behavior after the click.
- **Class imbalance matters more than it looks.** A naive model (same algorithm, no class balancing) hits 88.5% accuracy while only catching 8.5% of non-converters — a common but easy-to-miss trap with imbalanced targets. Using `class_weight="balanced"` lifts recall on non-converters to 39.3% on the same data, a real methodological fix rather than a cosmetic metric change.

## Recommendations

1. Shift budget from Awareness/Consideration toward Conversion-type campaigns — the clearest ROI lever in this data.
2. Prioritize on-site engagement (landing page experience, content relevance) over channel reallocation, since engagement metrics dominate feature importance.
3. Use email engagement (opens without clicks, clicks without return visits) as a retargeting signal.
4. Treat channel selection as a secondary lever — reallocating spend across channels is unlikely to move overall conversion much on its own.

## Files

- `Digital_Ad_Campaign_Conversion_Analysis.ipynb` — full analysis, code, and visuals
- `campaign_analysis_dashboard.png` — 4-panel summary visual
- `digital_marketing_campaign_dataset.csv` — source data
