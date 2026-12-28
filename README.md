# Anomaly Detection on LHC Olympics 2020 Data

# Research Question:

Can machine learning models trained only on normal background events (QCD) detect unusual particle collision events that they have never seen before?

# Dataset

LHC Olympics 2020 R&D Dataset (simulated data).

Source: Zenodo Record 6466204.

 # Methodology

 - Selected four features: jet masses (mj1, mj2) and tau21 values of both jets.
 - Used a sample of 200,000 events.
 - Divided the dataset into 70% training data and 30% testing data.
 - Trained both models using background (QCD) events only.
 - Compared two anomaly detection approaches:
      - Isolation Forest
      - Autoencoder using scikit-learn MLPRegressor.

  # Results
The following ROC AUC scores were obtained in a single experimental run.

| Model | 2-prong Signal | 3-prong Signal |

| Isolation Forest | 0.849 | 0.741 |

| Autoencoder (Bottleneck = 1) | 0.753 | 0.592 | 

# ROC Curve-2-prong Signal

# Limitations
- Only simulated data was used.
- Results were obtained using a single random seed.
- The autoencoder did not fully converge during training.
- Bottleneck size was selected by comparing performance on the test set.
- Feature selection was influenced by prior knowledge of the 2-prong signal.

 # Future Improvements
 - Add tau32 as an additional feature.
 - Repeat experiments using five different random seeds.
 - Rebuild the autoencoder using PyTorch.
 - Evaluate model performance more reliably across different experimental runs.

