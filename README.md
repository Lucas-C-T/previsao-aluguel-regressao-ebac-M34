<details>
<summary>🇬🇧 English Version (click to expand)</summary>

# Rental Price Prediction Project - EBAC

## 🎯 Objective
This project is part of EBAC's Data Science course and aims to perform predictive modeling of rental property values using simple, polynomial, and regularized linear regression techniques (Lasso, Ridge, and Elastic Net).

## 🛠️ Technologies Used
- Python 3.9+  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

## 📊 Methodology
1. **Data Exploration and Preparation:** Importing the rental dataset and separating the predictor variable (Private Area) and the target variable (Rental Price).  
2. **Feature Engineering:** Applying polynomial transformations with `PolynomialFeatures`.  
3. **Modeling:** Building a basic polynomial regression model as a comparison baseline.  
4. **Regularization:** Implementation and tuning of regularized models **Lasso**, **Ridge**, and **Elastic Net** to prevent overfitting.  
5. **Validation:** Evaluating model performance on the test set using the coefficient of determination ($R^2$).  
6. **Results:** Comparison and conceptual explanation of the behavior of L1, L2, and combined penalties in coefficient adjustment.  

---
*Project developed as part of EBAC's Data Science course.*
</details>

---


# Previsão de Preços de Aluguel - EBAC

## 🎯 Objetivo
Este projeto faz parte do curso de Data Science da EBAC e tem como objetivo realizar a modelagem preditiva do valor de aluguel de imóveis utilizando técnicas de regressão linear simples, polinomial e regularizada (Lasso, Ridge e Elastic Net).

## 🛠️ Tecnologias Utilizadas
- Python 3.9+
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 📊 Metodologia
1. **Exploração e Preparação dos Dados**: Importação da base de dados de locação e separação das variáveis preditora (Área Privativa) e alvo (Valor do Aluguel).
2. **Feature Engineering**: Aplicação de transformações polinomiais com o `PolynomialFeatures`.
3. **Modelagem**: Criação de um modelo de regressão polinomial básico como baseline de comparação.
4. **Regularização**: Implementação e ajuste dos modelos regularizados **Lasso**, **Ridge** e **Elastic Net** para prevenção de sobreajuste (overfitting).
5. **Validação**: Avaliação do desempenho dos modelos no conjunto de teste utilizando a métrica do coeficiente de determinação ($R^2$).
6. **Resultado**: Comparação e explicação conceitual sobre o comportamento das penalizações L1, L2 e combinada no ajuste dos coeficientes.
