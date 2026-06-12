# Amazon-Predictive-Analytics-Project-GEORDI
Across 626 fulfillment sites and 73,000+ PIT operators, Amazon faces $47M in avoidable repair costs. We used Monte Carlo simulation and Pareto analysis to identify the optimal Mixed Reality training deployment strategy, flipping a -41% ROI into a 50% return in 8 months..

## Overview

Project GEORDI is Amazon's Mixed Reality (MR) headset-based training program for Powered Industrial Truck (PIT) operators. This project was developed as part of the MS Business Analytics Experiential Projects program at the University of Colorado Boulder (Leeds School of Business), Spring 2026.

The core question: Is it financially viable to deploy MR training across Amazon's fulfillment network   and if so, where?

## The Problem

Amazon's 626 fulfillment sites collectively generate $46.7M in avoidable PIT repair costs annually across 72,939 operators and 6 business units. A blanket MR deployment across all sites requires a $15.2M upfront hardware investment, producing a -41.68% ROI and a $6.3M net loss in Year 1.

## Our Approach:

### Data
72,939 PIT operators across 626 active sites
151,044 certifications analyzed
Site-level avoidable repair spend, incident data, wage rates, MR hardware/software costs


### Methods
1. ROI Modeling: Built investment and savings models for full-network vs. targeted deployment scenarios
2. Pareto Analysis (80/20 Rule):   Identified that the top 20% of sites (125 locations) account for 80%+ of total repair spend ($37.6M of $46.7M)
3. Monte Carlo Simulation:   10,000-iteration stress test using triangular distributions (±15% variance) across hardware costs, repair savings, wage rates, and certification volume
4. Correlation Analysis:   Examined relationships between high-impact events, work orders, and total repair spend to surface hidden cost drivers

## Key Findings
 
| Metric | Full 626-Site Rollout | Top 20% (125 Sites) |
|---|---|---|
| Year 1 ROI | -41.68% | **+50.13%** |
| Year 1 Net Profit | -$6.3M | **+$2.2M** |
| Payback Period | 2.19 years | **8 months** |
| Monte Carlo Mean ROI | -32% | **+49%** |
| Probability of Positive ROI | ~5% | **90.3%** |
| Cost per Certification | $100.64 | **$53.55** 

## Qualitative Support

## Industry benchmarks reinforce the financial case:
PwC   MR learners are 275% more confident and 4x faster than classroom training
Amazon EU/UK   VR training produced measurable gains in employee confidence and engagement
Walmart   96% reduction in training time and 30% increase in employee satisfaction after MR rollout across 4,700+ stores

## Recommendation

Deploy MR training exclusively to the top 125 sites ranked by avoidable repair spend (above the 80th percentile threshold of $113,249). Use surplus returns from this phase to fund a data-driven expansion into remaining sites, supported by control group testing (t-tests, ANOVA) across 30–300 randomly selected lower-spend locations.

## Repository Structure
 
```
├── Amazon Final Report.pdf                              # Full written report
├── Amazon Final Presentation.pdf                        # Slide deck
├── Amazon_Poster.pdf                                    # Conference-style research poster
├── Final ROI Analysis Project GEORDI - Google Docs.pdf  # Detailed ROI calculations
├── Amazon_Project_Code-updated_.ipynb                   # Python analysis notebook
```

## Team

Vishwajit Mohan Kumar · Christian Cohan · Sienna Amorese
MS Business Analytics, Leeds School of Business, University of Colorado Boulder

## Tools & Skills

Python, SQL, Monte Carlo Simulation, Predictive ROI Modeling, Pareto Analysis, Data Visualization, Financial Modeling, Business Analytics
