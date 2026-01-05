# Multimodal UGC Satisfaction Analysis (Replication Code)

This repository contains the source code and key experimental results for our study on hotel guest satisfaction.

---

## Repository Contents

### 1. Code (Jupyter Notebooks)
Eight scripts covering the full analytical pipeline for transparency and peer review:
* **`Image_Content_LDA_TFIDF_Analysis.ipynb`**: Topic modeling and weight analysis for visual content.
* **`Review_Topic_Modeling_LDA_TFIDF.ipynb`**: Topic modeling and keyword weighting for textual reviews.
* **`Image_Semantic_Diversity_Analysis.ipynb`**: Semantic diversity calculations for image tags based on **HowNet** sememe trees.
* **`Review_Semantic_Diversity_Analysis.ipynb`**: Semantic diversity calculations for review text based on **HowNet** sememe trees.
* **`Model_Comparison_Textual_Features.ipynb`**: Performance evaluation using only textual review features.
* **`Model_Comparison_Textual+Visual_Features.ipynb`**: Performance evaluation integrating both textual and visual features.
* **`SHAP_Interpretability_Analysis.ipynb`**: Global/local feature importance and stability verification using SHAP values.
* **`Evaluation_Metrics_Summary.ipynb`**: Automated aggregation of all model performance metrics (Accuracy, F1, AUC, etc.).

### 2. Key Results & Supplemental Data
* **`Image_Diversity_Results.csv` & `Review_Diversity_Results.csv`**: Pre-calculated semantic diversity scores used in the predictive models.
* **`Appendix_Image_Tags_Sememes.csv`**: Detailed mapping table for image tag sememes.
* **`Appendix_Noun_Tags_Sememes.csv`**: Detailed mapping table for review noun sememes.
* **`LDA_Image_K3_10_Rounds_Keywords.txt`**: Extracted image topic keywords and distributions (10-round stability test).
* **`LDA_K7_10_Rounds_Keywords.txt`**: Extracted review topic keywords and distributions (10-round stability test).

---

## Data Availability Statement
Due to platform terms of service and user privacy considerations, the full raw dataset (collected from platforms like Ctrip and Dianping) is not publicly hosted here.

* **Computational Logic**: Users can inspect the `.ipynb` files to verify the complete data processing and modeling logic.
* **Full Dataset Access**: The raw data is available from the corresponding author upon reasonable request, as specified in the manuscript.

---

## Implementation Notes

* **Semantic Diversity**: To resolve "language drift" in Chinese UGC, metrics are computed using **HowNet** sememe trees.
* **Statistical Robustness**: All performance metrics reflect the **mean and standard deviation across 10 independent runs**.
* **Explainability**: Driving factors are validated via SHAP ranking stability analysis (Kendall's tau > 0.85).