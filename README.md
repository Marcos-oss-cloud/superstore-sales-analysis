# 📊 Superstore Sales Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas) ![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen) ![License](https://img.shields.io/badge/License-MIT-green)



An end-to-end Exploratory Data Analysis (EDA) project developed using Python to identify business insights from the Sample Superstore dataset.

---

# 📌 Project Overview

This project analyzes sales data from a retail company to identify patterns related to products, customers, discounts, regions, shipping modes, and profitability.

The main objective is to transform raw sales data into actionable business insights that support data-driven decision making.

---

# 🎯 Objectives

- Clean and prepare the dataset
- Explore business performance through data analysis
- Identify opportunities to improve profitability
- Generate business-oriented insights
- Develop a complete EDA portfolio project

---

# ❓ Business Questions

This project answers the following business questions:

1. Which product category generates the highest sales revenue?
2. Which product category generates the highest total profit?
3. Which sub-categories generate the highest sales and profit?
4. Does discount affect profitability?
5. Which customer segment generates the highest sales and profit?
6. Which regions and states generate the highest sales and profit?
7. How have sales and profits evolved over time?
8. Which shipping mode performs best?
9. Who are the most valuable customers?
10. Which products generate the highest sales and profit?

---

# 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

# 📈 Project Workflow

Business Understanding

↓

Data Loading

↓

Initial Data Exploration

↓

Data Cleaning

↓

Business Analysis (10 Business Questions)

↓

Executive Summary

↓

Business Recommendations

↓

Conclusion

---
# 📈 Project Results
## Sales by Category

![Sales by Category](images/sales_by_category.png)

---

## Average Profit by Discount

![Average Profit by Discount](images/Average%20Profit%20by%20Discount.png)

---

## Monthly Sales Trend

![Monthly Sales Trend](images/Monthly%20Sales%20Trend.png)

---

## Top Products by Sales

![Top Products by Sales](images/top_products_sales.png)



# 💡 Key Business Insights

- **Overall Performance:** Total revenue reached **$2.30M** ($2,297,201) with **$286.4K** ($286,397) in net profit (**12.5%** overall profit margin).
- **Category Imbalance:** **Technology** ($145.5K profit) and **Office Supplies** ($122.5K) generate **~94% of total profit**, whereas **Furniture** ($742.0K sales) yields only **$18.5K** in profit (**2.5% margin**).
- **Discount Threshold (>20%):** Orders with **no discount** average a **29.5% margin** and **1–20% discounts** remain profitable at **11.9%**, while every tier **above 20% loses money** (**-10.0%** at 21–30%, **-24.8%** at 31–50%, and **-119.2%** above 50%).
- **Top & Bottom Sub-Categories:** **Copiers** (+$55.6K), **Phones** (+$44.5K), and **Accessories** (+$41.9K) lead profitability, while **Tables** (-$17.7K), **Bookcases** (-$3.5K), and **Supplies** (-$1.2K) are the only loss-making lines.
- **Regional Gap:** **West** leads with **$108.4K** in profit (14.9% margin), while **Central** lags behind with **$39.7K** (7.9% margin).

---

# 📋 Business Recommendations

- Review discount strategies to avoid excessive reductions in profit.
- Prioritize investment in high-margin products.
- Investigate products with high sales but low profitability.
- Strengthen relationships with highly profitable customers.
- Prepare inventory and marketing campaigns for seasonal demand.
- Replicate successful regional strategies in lower-performing markets.

---

# 📂 Repository Structure

```
superstore-sales-analysis/

│
├── notebook/
│     Superstore_Sales_Analysis.ipynb
│
├── data/
│     SampleSuperstore.csv
│
├── images/
│
├── requirements.txt
│
└── README.md
```

---

# ▶️ How to Run

## ▶️ Como Executar Localmente (Passo a Passo)

> **Pré-requisitos:** Ter o [Python](https://www.python.org/downloads/) (marque *"Add python.exe to PATH"* na instalação) e o [Git](https://git-scm.com/downloads) instalados no computador.

1. **Abra o terminal na pasta desejada:**
   * No Windows, abra o Explorador de Arquivos, entre na pasta onde deseja salvar o projeto (ex: `Documentos`), clique na barra de endereço lá em cima, digite `cmd` e pressione **Enter**.

2. **Baixe o projeto (clone) e entre na pasta dele:**
   *(Execute um comando por vez, apertando **Enter** após cada linha)*
   ```bash
   git clone https://github.com/Marcos-oss-cloud/superstore-sales-analysis.git
   ```
   ```bash
   cd superstore-sales-analysis
   ```

3. **Crie um ambiente virtual isolado (`venv`):**
   ```bash
   python -m venv venv
   ```

4. **Ative o ambiente virtual:**
   * **No Windows (Prompt de Comando / CMD):**
```bash
venv\Scripts\activate
```
   * **No Linux / macOS:**
```bash
source venv/bin/activate
```
   *(Você saberá que funcionou quando aparecer `(venv)` no início da linha do terminal.)*

5. **Instale as bibliotecas necessárias:**
   ```bash
   pip install -r requirements.txt
   ```

6. **Inicie o Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
   * Uma aba abrirá automaticamente no seu navegador. Clique na pasta `notebook/` e abra o arquivo `.ipynb` para visualizar ou executar o código.

# 🚀 Future Improvements

- Develop an interactive Power BI dashboard.
- Build predictive sales models.
- Perform customer segmentation.
- Forecast future sales.
- Analyze customer lifetime value.

---

# 📚 Dataset

Sample Superstore Dataset

Source:
Kaggle

---

# 👨‍💻 Author

Marcos Paulo Mestiço Vieira Queiroz

Industrial Engineering Student @ UNICAMP

Aspiring Data Analyst

LinkedIn:
www.linkedin.com/in/marcos-paulo-mestiço

GitHub:
https://github.com/Marcosmesticodev 

