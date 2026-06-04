# Amazon Food Product Sentiment Analysis

## Business Questions
1. What proportion of reviews are positive, negative, and neutral and do VADER and TextBlob agree on the split?
2. Where do the two tools disagree — and what does that reveal about the limits of automated sentiment on food-category text?
3. What complaint themes dominate 1-star reviews and are they operationally fixable without product reformulation?
4. 
## Key Findings
1. 78.1% of reviews are positive by star rating platform bias is expected and confirmed. The actionable metric is the negative rate: 14.4% by star rating, 9.8% by VADER, 7.0% by TextBlob. A brand tracking only its positive score is measuring the platform floor, not its own performance.
2. VADER and TextBlob agreed on 83.5% of classifications.The 16.5% disagreement rate concentrated in hedged language ("great flavour but arrived damaged"), sarcasm, and food-specific vocabulary "bland", "watery", "stale" that neither general-purpose lexicon scores reliably. Positive vs Negative flips were rare (6.2%); most disagreements were Positive vs Neutral boundary calls.
3. Taste/Flavour dominates 1-star reviews at 64% of all complaint mentions (49,972 reviews). This typically reflects raw material variability, shelf-life failures, or a mismatch between flavour description and actual product, the last of which is addressable through better labelling without any reformulation. Packaging damage (13%) is a logistics fix. Quality/Label complaints (9%) are low in volume but high in   regulatory risk and should be escalated immediately.

## Tools Used
Python   ·  Pandas   ·   VADER   ·   TextBlob   ·   Tableau

## Dataset
Amazon Fine Food Reviews Kaggle (Snap)   .  568,454 total reviews  

## Dashboard
https://public.tableau.com/app/profile/angela.paul2117/viz/Amazon_Sentiment2/Dashboard1?publish=yes

## Repository Structure
- amazon_sentiment2.ipynb      - full analysis notebook
- exports/                      - CSVs for Tableau
q1_sentiment_distribution2.csv
q2_agreement2.csv
q2_disagreement2.csv
q3_complaint_themes2.csv
- /memo/brand_memo_Final.docx    -  findings summary

## Skills Demonstrated
NLP   .  VADER  ·  TextBlob  ·  Tool comparison  ·  Keyword frequency analysis  ·  Text cleaning   ·   
Tableau dashboard design   ·   Brand analyst framing   ·   Food safety
interpretation
