# Pathway-Informed MOLI for Cisplatin Response Prediction

This project investigates whether incorporating biological pathway information into deep learning architectures improves cancer drug response prediction and generalization across independent datasets. We extend the Multi-Omics Late Integration (MOLI) framework to explore pathway-informed neural networks, PCA-based dimensionality reduction, and hybrid architectures using gene expression data for cisplatin response prediction.

## Datasets

- **GDSC (Genomics of Drug Sensitivity in Cancer):** Cancer cell line gene expression and drug response data used for model training and five-fold cross-validation.
- **TCGA (The Cancer Genome Atlas):** Patient gene expression and clinical drug response data used for independent external evaluation.
- **PRISM:** Cancer cell line drug response data used for independent external evaluation.
- **gCSI (Genentech Cell Line Screening Initiative):** Cancer cell line drug response data used for independent external evaluation.

PRISM and gCSI drug response data were obtained through PharmacoDB.

The preprocessed datasets can be found here: [Full Data](https://drive.google.com/drive/folders/16BiM1fmQKLE-4742_MBAXrSKau0Dr0kr?usp=sharing). (Google Drive link - Can only access through Columbia account)

## Data Processing Notebooks

- **`data_acquisition.ipynb`** — Downloads and extracts expression and drug response data, harmonizes cell line identifiers across datasets, and removes overlapping GDSC cell lines from PRISM and gCSI to establish independent external evaluation sets.

- **`data_preprocessing.ipynb`** — Harmonizes gene identifiers, applies rank normalization, generates binary drug response labels for PRISM and gCSI, and prepares completely processed datasets using training-only variance filtering and standardization to prevent data leakage.

These notebooks should be executed sequentially to reproduce the preprocessed datasets used by the model notebooks.

## Model Notebooks

- **`MOLI_original_OnlyExpression.ipynb`** — Recreates the expression-only MOLI baseline for cisplatin response prediction, following the original implementation by Sharifi-Noghabi et al. as closely as possible. Performs a five-fold cross-validated random hyperparameter search on GDSC, trains with combined classification and triplet loss, and evaluates the selected model on TCGA, PRISM, and gCSI using AUROC and AUPRC.

- **`elastic_net.ipynb`** — Implements an elastic net logistic regression classifier as a linear benchmark for cisplatin response prediction. Uses all genes and the same five cross-validation folds as MOLI, searches over regularization strength and L1 ratio, and evaluates the selected model on TCGA, PRISM, and gCSI using AUROC and AUPRC.

- **`Genomics_Random_Forest.ipynb`** — Implements a GPU Random Forest classifier using RAPIDS cuML as a nonlinear benchmark for cisplatin response prediction. Performs five-fold cross-validation on GDSC across 48 hyperparameter configurations, addresses minority-class oversampling, and evaluates the final model on TCGA, PRISM, and gCSI using AUROC and AUPRC.

- **`Genomics_XGBoost.ipynb`** — Implements a GPU XGBoost classifier as an additional nonlinear benchmark for cisplatin response prediction. Performs five-fold cross-validation on GDSC across 64 hyperparameter configurations, addresses class weighting to manage class imbalance, and evaluates the selected model on TCGA, PRISM, and gCSI using AUROC and AUPRC.

- **`pathway_informed_hallmark.ipynb`** — Implements a pathway-informed MOLI architecture using MSigDB Hallmark gene sets to restrict gene-to-pathway connections based on known biological associations. Evaluates whether incorporating biological pathway information improves cisplatin response prediction and external generalization.

- **`Randomly_Masked_MOLI.ipynb`** — Implements a randomly masked MOLI architecture as a control for the Hallmark pathway-informed model. Uses the degree-preserving double-edge swapping to randomize gene-to-pathway connections while maintaining the same input genes, hidden units, and sparsity. Investigates whether the biological pathway connectivity provides predictive value beyond sparsity alone.

- **`pathway_informed_reactome.ipynb`** — Extends the Hallmark pathway-informed MOLI architecture using Reactome gene sets to increase gene coverage and pathway representation capacity. Investigates whether broader biological coverage improves predictive performance across independent datasets.

- **`Global_PCA_MOLI.ipynb`** — Applies principal component analysis (PCA) to the gene expression matrix, retaining 256 principal components as input to a fully connected MOLI encoder. Evaluates whether data-driven dimensionality reduction improves generalization without imposing biological pathway constraints.

- **`Pathway_PCA_MOLI.ipynb`** — Applies PCA independently within each Reactome pathway and uses the first principal component of each pathway as input to the MOLI encoder. Investigates whether fixed, biologically organized dimensionality reduction preserves information relevant to cisplatin response prediction.

- **`PCA_Initialized_Reactome_MOLI.ipynb`** — Initializes the trainable gene-to-pathway connection weights of the Reactome-informed MOLI encoder using pathway-specific PCA loadings. Combines unsupervised initialization with supervised representation learning to investigate whether data-driven initialization improves pathway-informed prediction.

- **`Hybrid_Reactome_PCA_MOLI.ipynb`** — Implements a dual-branch MOLI architecture that combines learned Reactome pathway embeddings with global PCA-derived representations through feature concatenation. Investigates whether biological pathway information and data-driven transcriptional representations provide complementary predictive information.

## Data Availability and Disclaimer

The preprocessed datasets used in this project are provided through the Google Drive link above to facilitate reproducibility of our experiments. These datasets are derived from publicly available research resources and have been processed according to our experimental pipeline.

We do not claim ownership of the original datasets. All underlying data remain subject to the respective data providers' licensing, access, and usage requirements. Users are responsible for complying with these terms.

Local data paths in the notebooks may need to be modified before execution.

This project is intended for academic and research purposes only and is not intended for clinical use.

## Acknowledgments

A substantial portion of the code in these notebooks is adapted from the original MOLI implementation by Sharifi-Noghabi et al. (2019). We modified and extended the original framework to incorporate biological pathway information, PCA-based dimensionality reduction, alternative encoder architectures, and an independent external evaluation framework. [MOLI](https://github.com/hosseinshn/MOLI)

We acknowledge the original MOLI authors and the developers and contributors of GDSC, TCGA, PRISM, gCSI, PharmacoDB, MSigDB, and Reactome for making their research resources available.

## Reference

Sharifi-Noghabi, H., Zolotareva, O., Collins, C. C., & Ester, M. (2019). MOLI: multi-omics late integration with deep neural networks for drug response prediction. *Bioinformatics*, 35(14), i501–i509. https://doi.org/10.1093/bioinformatics/btz318

