# Prédiction du Churn Client par Machine Learning

## Contexte
Prédiction des clients susceptibles de résilier leur contrat dans le secteur Telco, sur un dataset de 7 043 clients IBM.

## Problème
Identifier en amont les clients à risque pour permettre aux équipes marketing de lancer des campagnes de rétention ciblées.

## Résultats

| Modèle | Précision | Rappel | F1-Score | ROC-AUC |
|--------|-----------|--------|----------|---------|
| Random Forest | 56.22% | 58.02% | 57.11% | 0.8225 |
| XGBoost | 55.13% | 57.49% | 56.28% | 0.8033 |
| Régression Logistique | 50.95% | 78.88% | 61.91% | 0.8389 |

**Meilleur modèle : Régression Logistique (ROC-AUC = 0.8389)**

## Facteurs clés du Churn (SHAP)
1. Type de contrat (Month-to-month = risque élevé)
2. Ancienneté du client (tenure)
3. Charges mensuelles (MonthlyCharges)

## Technologies
- Python, Scikit-learn, XGBoost, SHAP
- Imbalanced-learn (SMOTE)
- Pandas, NumPy, Matplotlib, Seaborn

## Structure