# Online Retail: Customer Segments and Market Basket Analysis

A data mining project that follows the KDD process on 541,909 invoice lines from a UK online gift retailer (1 December 2010 to 9 December 2011).

It answers three questions:

1. Who spends the most?
2. Which customers may place no order in the next 70 days?
3. Which products do shoppers buy together?

## Key results

| Question | Method | Result |
|---|---|---|
| Who spends the most? | RFM + K-means (k = 2, silhouette 0.433) | 38.37% of customers made 84.94% of gross purchases |
| Who may go inactive? | KNN, Gaussian Naive Bayes, decision tree | Naive Bayes found 331 of 355 inactive test customers; the tree had the best accuracy (67.08%) |
| How much will they spend? | Linear regression | Mean absolute error of £509, against £940 for predicting the average |
| What sells together? | Apriori | 78.8% of baskets with the Green Regency teacup set also had the Roses set; 76.3% on later orders |

### Classifier comparison (723 test customers)

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| KNN (k = 5) | 65.56% | 65.50% | 63.10% | 64.28% |
| Gaussian Naive Bayes | 64.45% | 58.69% | **93.24%** | **72.03%** |
| Decision tree | **67.08%** | 64.52% | 73.24% | 68.60% |
| Majority baseline | 50.90% | 0% | 0% | 0% |

Naive Bayes misses few inactive customers but flags 233 who came back. The tree flags 143. The better choice depends on what each contact costs.

## Charts

**Monthly gross purchases**

![Monthly gross purchases](images/monthly_purchases.png)

**Three historical customer groups, projected with PCA**

![Customer clusters](images/customer_clusters.png)

**Decision tree, top levels**

![Decision tree](images/decision_tree.png)

## KDD steps

1. **Cleaning:** remove duplicates, missing IDs, invalid codes and returns (541,909 lines down to 391,150)
2. **Selection and EDA:** summary statistics, outliers, correlation
3. **Transformation:** RFM table, log scaling, PCA, basket encoding
4. **Data mining:** K-means, KNN, Naive Bayes, decision tree, linear regression, Apriori
5. **Evaluation:** silhouette, confusion matrices, MAE, and a check of the top product pair on later orders

## Files

| File | Contents |
|---|---|
| `DM_KDD.ipynb` | Full analysis with outputs |
| `DM_Report.pdf` | Written report (10 pages) |
| `DM_Presentation.pptx` | Slides |
| `Dataset.zip` | The dataset as CSV |

## Run it

```bash
pip install -r requirements.txt
unzip Dataset.zip
jupyter notebook DM_KDD.ipynb
```

In Google Colab, upload the notebook, add `Dataset.csv` to the Files pane, and choose **Runtime > Run all**.

## Limitations

- The data covers one retailer and about one year, and the 70-day test window includes holiday shopping.
- Purchases without a customer ID are excluded.
- Amounts are gross purchases, not profit.
- Buying two products together does not prove that suggesting one will sell it. The report proposes randomized tests.

## Data source

Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original workbook was converted to CSV.
