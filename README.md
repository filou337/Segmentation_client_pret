# 💳 Segmentation clientèle des prêts – Projet de clustering

Projet de **segmentation de clients de prêts** à partir de données bancaires (revenus, montants de prêt, historique de crédit, etc.).  
L’objectif est d’identifier des **profils de risque et de comportement** afin d’aider une institution financière à :

- Mieux **cibler ses offres de crédit**  
- Adapter ses **politiques d’octroi et de risque**  
- Prioriser les segments à plus forte **valeur** ou à **risque élevé**

---

## 🧾 Vue d’ensemble du projet

- **Type de projet** : Data Science / Machine Learning non supervisé (clustering)  
- **Cas d’usage** : segmentation de clients de prêts immobiliers/consommation  
- **Technos** : Python, Jupyter, pandas, NumPy, seaborn, matplotlib, scikit-learn (PCA & métriques de clustering)  
- **Jeu de données brut** : `loan-data.csv` – 981 observations, 13 variables  
- **Jeu de données enrichi** : `loan_data_processed.csv` – 23 variables, incluant des KPI financiers (DTI, revenus mensuels, capacité d’épargne, etc.)

---

## 🎯 Objectifs métier

1. **Comprendre le profil des clients de prêts**  
   - Genre, situation maritale, niveau d’éducation, zone géographique  
   - Revenus du demandeur et du co-emprunteur  
   - Montant du prêt, durée, historique de crédit

2. **Créer des segments homogènes** de clients sur la base :
   - de leur **capacité de remboursement**,  
   - de leur **niveau de risque**,  
   - de leur **profil socio-économique**.

3. Préparer le terrain pour :
   - des **stratégies marketing ciblées**  
   - une future **modélisation supervisée** (score de crédit, probabilité de défaut, etc.)

---

## 🗂 Données

### 1. Fichier brut : `loan-data.csv`

Dimensions : **981 lignes × 13 colonnes**  

Principales variables :

- `Gender` – Homme / Femme  
- `Married` – Marié / Non marié  
- `Dependents` – Nombre de personnes à charge  
- `Education` – Graduate / Not Graduate  
- `Self_Employed` – Indépendant ou non  
- `ApplicantIncome`, `CoapplicantIncome` – Revenus bruts  
- `LoanAmount` – Montant du prêt  
- `Loan_Amount_Term` – Durée du prêt  
- `Credit_History` – Historique de crédit (binaire)  
- `Property_Area` – Rural / Semi-urban / Urban  
- `Loan_Status` – Y / N (variable très incomplète, > 30 % de NaN, utilisée uniquement à titre exploratoire)

### 2. Fichier enrichi : `loan_data_processed.csv`

Dimensions : **981 lignes × 23 colonnes**  

En plus des variables encodées/normalisées, on crée plusieurs **KPI financiers** :

- `Monthly_ApplicantIncome`, `Monthly_CoapplicantIncome`  
- `Monthly_total_income` – revenu total mensuel du foyer  
- `Y_Total_Income` – revenu annuel estimé  
- `Equated_Monthly_instalement_proxy` – proxy de mensualité de prêt  
- `DTI_monthly_proxy` – **Debt-to-Income ratio** approximatif  
- `Loan_to_monthly_income` – ratio montant de prêt / revenu mensuel  
- `Income_per_dependent` – revenu par personne à charge  
- `Savings_Capacity` – capacité d’épargne résiduelle  
- `Income_Category` – catégorisation de revenu (basse / moyenne / élevée, encodée)

---

## 🧱 Structure du projet

*(à adapter si tu ranges tes fichiers dans des sous-dossiers)*

```text
.
├── 01_cadrage_preprocessing.ipynb     # Cadrage + nettoyage + premières transformations
├── 02_eda.ipynb                       # Analyse exploratoire (EDA)
├── 03_Feature engineering.ipynb       # Création des KPI et variables dérivées
├── 04_Clusturing.ipynb                # PCA + préparation du clustering (et futures itérations)
├── loan-data.csv                      # Données brutes
├── loan_data_processed.csv            # Données prétraitées / enrichies
└── README.md                          # Ce document
