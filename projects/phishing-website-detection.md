# Phishing Website Detection (Python)

**Theme:** Threat intelligence and investigation · **Type:** Individual, university report · **Year:** 2026
**Skill areas:** [Data analysis and machine learning](../SKILLS.md#data-analysis-and-machine-learning) · [Threat intelligence and ATT&CK](../SKILLS.md#threat-intelligence-and-attck) · [Incident and malware analysis](../SKILLS.md#incident-and-malware-analysis)

## Summary

A data analysis of 11,055 labelled websites (30 coded features) to see which signals separate phishing from legitimate sites, and what a classifier costs an analyst in false alerts. I answered three questions, then tested the findings with a Random Forest.

## What I did

- Described the data, checked class balance (44.3% phishing) and compared features by class.
- Trained a 100-tree Random Forest on an 80/20 stratified split. Test accuracy was 97.4% and five-fold cross-validated accuracy was 97.0%. It caught 96.1% of phishing sites with 98% precision.
- Found that SSL certificate state and URL anchor features carried 57% of the model's importance.
- Retrained on those two features only: 91.4% accuracy, but missed phishing sites rose from 38 to 114 and false positives from 19 to 77.
- Compared the cost of false alerts: a popularity-only rule flagged 29.8% of legitimate sites, against 1.5% for the full model.


## What went as expected

- Two features alone caught 88.4% of phishing sites, which makes them useful for fast first triage.
- The full model clearly outperformed any single feature or pair.

## What didn't

- About 66% of test sites repeated a training pattern, so the headline accuracy was optimistic. On the 5,849 unique rows, cross-validated accuracy fell to 94.6%.
- Domain registration length behaved unexpectedly: sites with long registrations were more often phishing. With only coded values I could not test why.
- The feature set dates from 2012, so the SSL signal may be weaker today. There was also no analyst time data, so cost was measured in false alerts, not hours.

## Learnings

- Check for duplicates and leakage before trusting an accuracy figure.
- Validate published rules of thumb against current data.
- Choose between recall and false positives for the organisation: a bank might accept more false alerts to miss less phishing.

## Tools

Python, Pandas, scikit-learn, Random Forest, cross-validation

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
