# Customer Segment Profiles

## Week 11 — Customer Segmentation & Prediction

This document summarizes the customer segments identified using K-Means clustering.


---

## Premium / High-Value Customers

**Cluster:** 0

**Customer Count:** 50

**Segment Percentage:** 10.00%

**Churn Rate:** 9.04%

### Average Characteristics

- **Tenure:** 21.12
- **MonthlyCharges:** 168.64
- **TotalCharges:** 5579.58
- **SeniorCitizen:** 0.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Budget-Conscious Customers

**Cluster:** 1

**Customer Count:** 62

**Segment Percentage:** 12.40%

**Churn Rate:** 5.80%

### Average Characteristics

- **Tenure:** 52.47
- **MonthlyCharges:** 83.79
- **TotalCharges:** 2297.27
- **SeniorCitizen:** 1.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## New Customers

**Cluster:** 2

**Customer Count:** 56

**Segment Percentage:** 11.20%

**Churn Rate:** 22.73%

### Average Characteristics

- **Tenure:** 15.16
- **MonthlyCharges:** 129.77
- **TotalCharges:** 2442.80
- **SeniorCitizen:** 1.00

### Business Recommendation

Medium-priority retention strategy. Monitor customer engagement and provide personalized offers to reduce churn risk.


---

## New Customers

**Cluster:** 3

**Customer Count:** 54

**Segment Percentage:** 10.80%

**Churn Rate:** 22.73%

### Average Characteristics

- **Tenure:** 24.94
- **MonthlyCharges:** 101.11
- **TotalCharges:** 1631.93
- **SeniorCitizen:** 0.00

### Business Recommendation

Medium-priority retention strategy. Monitor customer engagement and provide personalized offers to reduce churn risk.


---

## Premium / High-Value Customers

**Cluster:** 4

**Customer Count:** 60

**Segment Percentage:** 12.00%

**Churn Rate:** 9.04%

### Average Characteristics

- **Tenure:** 41.75
- **MonthlyCharges:** 160.53
- **TotalCharges:** 5817.67
- **SeniorCitizen:** 1.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Budget-Conscious Customers

**Cluster:** 5

**Customer Count:** 62

**Segment Percentage:** 12.40%

**Churn Rate:** 5.80%

### Average Characteristics

- **Tenure:** 56.89
- **MonthlyCharges:** 76.97
- **TotalCharges:** 5571.60
- **SeniorCitizen:** 0.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Budget-Conscious Customers

**Cluster:** 6

**Customer Count:** 71

**Segment Percentage:** 14.20%

**Churn Rate:** 5.80%

### Average Characteristics

- **Tenure:** 32.15
- **MonthlyCharges:** 68.08
- **TotalCharges:** 6143.39
- **SeniorCitizen:** 1.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Premium / High-Value Customers

**Cluster:** 7

**Customer Count:** 56

**Segment Percentage:** 11.20%

**Churn Rate:** 9.04%

### Average Characteristics

- **Tenure:** 53.91
- **MonthlyCharges:** 166.14
- **TotalCharges:** 2853.98
- **SeniorCitizen:** 0.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Budget-Conscious Customers

**Cluster:** 8

**Customer Count:** 29

**Segment Percentage:** 5.80%

**Churn Rate:** 5.80%

### Average Characteristics

- **Tenure:** 14.72
- **MonthlyCharges:** 66.28
- **TotalCharges:** 6279.55
- **SeniorCitizen:** 0.00

### Business Recommendation

Maintain strong customer experience. Use loyalty programs and targeted upgrades to strengthen long-term retention.


---

## Methodology

Customer segments were created using K-Means clustering.

The number of clusters was evaluated using:

- Elbow Method
- Silhouette Score

Hierarchical clustering and DBSCAN were also implemented for comparison.

The final business profiles are based primarily on the K-Means segmentation because it provides a consistent number of customer groups suitable for segment-specific prediction models.

## Business Use

These segments can support:

- Customer retention
- Personalized marketing
- Customer prioritization
- Loyalty programs
- Targeted offers
- Churn reduction
