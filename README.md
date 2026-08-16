Hybrid Recommender System for E-Commerce

A machine learning-based hybrid recommender system that combines **FP-Growth Association Rule Mining** with **Neural Collaborative Filtering (NCF)** to generate personalized product recommendations for e-commerce customers.

📌 Project Overview

This project develops a hybrid recommendation approach that combines two complementary techniques:

- **FP-Growth** identifies relationships and co-occurrence patterns between products purchased together.
- **Neural Collaborative Filtering (NCF)** learns user-item interaction patterns using a neural network.
- The **Hybrid Recommender** combines both approaches to generate personalized product recommendations.

The system is designed to capture both **product association patterns** and **individual user preferences**.

🎯 Objectives

- Analyze customer purchase behavior from an e-commerce transaction dataset.
- Discover frequently purchased product combinations using FP-Growth.
- Learn user-item preferences using Neural Collaborative Filtering.
- Combine association-rule and neural recommendation scores.
- Generate personalized product recommendations.
- Evaluate the recommendation system using a leave-one-out evaluation approach and the Paverage metric.

📊 Dataset

**Dataset:** Online Retail UCI Dataset
**File:** `Online_Retail.xlsx`

The dataset contains e-commerce transaction information including:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Customer ID

Data Preprocessing

The following preprocessing steps were applied:

1. Selected relevant transaction columns.
2. Removed rows with missing customer, product description, or stock code information.
3. Converted customer IDs, invoice numbers, descriptions, and dates to appropriate formats.
4. Removed cancelled invoices.
5. Removed transactions with non-positive quantities.
6. Removed products appearing fewer than 10 times to reduce noise.
7. Sorted transactions chronologically.

🔀 Train/Test Split

A temporal **80/20 split** was used based on the invoice date.

- **80%** of transactions → Training data
- **20%** of transactions → Test data

The training data was used to construct transaction baskets, association rules, and user-item interactions.

🌳 FP-Growth Association Rule Mining

Transaction baskets were created by grouping products purchased within each invoice.

Baskets containing fewer than two products were excluded for association-rule mining.

Parameters

| Parameter | Value |
|---|---:|
| Minimum Support | 0.01 |
| Minimum Confidence | 0.50 |
| Minimum Lift | 1.20 |

FP-Growth was used to identify frequent itemsets, followed by association-rule generation.

Rules were filtered using lift and ranked using an enhanced score:

`Rule Score = Confidence × Lift`

The highest-scoring applicable rule was selected for each recommendation candidate.

🧠 Neural Collaborative Filtering

The NCF component uses a hybrid **GMF + MLP** architecture.

GMF Branch

The Generalized Matrix Factorization branch learns user-item interactions through element-wise multiplication of user and item embeddings.

MLP Branch

The Multi-Layer Perceptron branch concatenates user and item embeddings and passes them through multiple neural network layers.

Architecture:

- Embedding dimension: 64
- Dense layer: 256 neurons
- Batch Normalization
- ReLU activation
- Dropout
- Dense layer: 128 neurons
- Batch Normalization
- ReLU activation
- Dropout
- Dense layer: 64 neurons
- ReLU activation
- Dense layer: 32 neurons
- ReLU activation

The GMF and MLP outputs are fused and passed through a final sigmoid layer.

⚙️ NCF Training

Negative sampling was used to create positive and negative user-item interactions.

Training Configuration

| Parameter | Value |
|---|---:|
| Epochs | 15 |
| Batch Size | 512 |
| Learning Rate | 0.001 |
| Negative Sampling Ratio | 4 |
| Early Stopping Patience | 3 |
| Optimizer | Adam |
| Loss Function | Binary Cross Entropy |
| Embedding Dimension | 64 |

A 90/10 split of training interactions was used for validation and early stopping.

🔗 Hybrid Recommendation

The final recommender combines:

- FP-Growth recommendation scores
- NCF prediction scores

Scores are normalized using **Min-Max normalization** before blending.

The hybrid weighting uses:

`Alpha = 0.85`

This makes FP-Growth the dominant component while allowing NCF to contribute when association-rule coverage is limited.

The system dynamically adjusts the effective FP-Growth weight based on recommendation coverage.

📈 Evaluation

The recommendation system uses a **leave-one-out evaluation** strategy.

For each eligible invoice:

1. The final purchased product is hidden.
2. The remaining products form the input basket.
3. The hybrid model generates a recommendation.
4. The recommended product is compared with the hidden product.
5. The confidence/probability of successful recommendations is used to calculate Paverage.

Evaluation Metric

**Paverage** is calculated as the mean confidence of successful next-product predictions.

The notebook also compares the obtained Paverage with a paper baseline of **69.34%**, achieving **82.59%**.

📁 Output Files

The notebook generates the following output files:

- `recommendations_output.csv` — generated customer/product recommendations
- `association_rules.csv` — filtered FP-Growth association rules
- `model_summary.csv` — summary of evaluation metrics and model information

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- PyTorch
- mlxtend
- FP-Growth
- Neural Collaborative Filtering
- Association Rule Mining
- Google Colab / Jupyter Notebook

💻 Project Workflow

```text
Online Retail Dataset
        ↓
Data Cleaning & Preprocessing
        ↓
Temporal Train/Test Split
        ↓
     ┌───────────────┐
     │ Training Data │
     └───────┬───────┘
             ↓
     ┌───────────────────────┐
     │                       │
     ↓                       ↓
FP-Growth              Neural Collaborative
Association Rules      Filtering (GMF + MLP)
     │                       │
     ↓                       ↓
FP Recommendation      NCF Recommendation
Scores                 Scores
     │                       │
     └───────────┬───────────┘
                 ↓
        Score Normalization
                 ↓
        Hybrid Recommendation
                 ↓
       Personalized Product
          Recommendation
                 ↓
          Paverage Evaluation
```
