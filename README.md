# Megaline — Qual plano de celular gera mais receita?

> Comparar os planos Surf e Ultimate de uma operadora com estatística descritiva e testes de hipóteses.

## O que fiz
- Juntei 5 tabelas (chamadas, mensagens, internet, planos, usuários) e calculei o consumo e a receita mensais por usuário.
- Comparei o comportamento dos clientes de cada plano com histogramas, boxplots e estatística descritiva.
- Testei duas hipóteses com SciPy: receita Surf vs Ultimate e região NY-NJ vs demais regiões.

## Resultado
- A receita média é diferente entre os planos e entre NY-NJ e as outras regiões.
- O plano Surf tem receita mais variável (com outliers); o Ultimate é mais estável e previsível.

## Tecnologias
Python · pandas · NumPy · Matplotlib · Seaborn · SciPy

## Como ver
Abra [`megaline_planos.ipynb`](megaline_planos.ipynb) aqui no GitHub (com gráficos e resultados).
Para executar: `pip install -r requirements.txt` e Jupyter. Os dados são da TripleTen e não estão incluídos.

---
Projeto do bootcamp **Analista de Dados – TripleTen** (Sprint 4). Autor: [Ozeias Ramos](https://www.linkedin.com/in/ozeias-ramos-107a8211a)
