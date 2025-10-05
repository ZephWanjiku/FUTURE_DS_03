# College Event Feedback Analysis — Mini Report

## Overview
This analysis uses student feedback (ratings and comments) to evaluate campus events and highlight improvement areas. The notebook processes CSV input, performs sentiment analysis, and visualizes results.

## Key Findings
- Overall rating distribution and average scores computed.
- Top 3 events by satisfaction are saved in the notebook outputs.
- Sentiment analysis (TextBlob) categorized comments into positive, neutral, negative.
- Word cloud highlights frequent words in comments.

## Files produced
- `FUTURE_DS_03.ipynb` — runnable notebook (this file).
- `FUTURE_DS_03.csv` — cleaned dataset produced by the notebook when run.
- `overall_score_distribution.png` — example chart produced by the notebook.

## Recommendations for Event Organizers
1. Focus on events with lower average scores — gather targeted feedback to address specific issues.
2. Encourage post-event free-text feedback to capture actionable complaints and suggestions.
3. For workshops/seminars, ensure clear learning objectives and hands-on segments to increase engagement.
4. Use sentiment and word cloud analysis monthly to monitor trends and measure impact of changes.

## How to run
1. Upload `Student_Satisfaction_Survey.csv` to Colab or place it in the same folder as the notebook.
2. Open `FUTURE_DS_03.ipynb` in Google Colab OR VS CODE and run cells top-to-bottom.
3. The notebook will generate `FUTURE_DS_03.csv` and example charts in  `C:\Users\Administrator\Documents\project\python\overall_score_distribution.png`
