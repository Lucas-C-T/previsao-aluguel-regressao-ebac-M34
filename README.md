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
