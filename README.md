# 📊 Análise Exploratória de Vendas | Portfólio BI

> Qual produto e qual região sustentam o lucro da empresa? E onde devemos investir?

Projeto de análise de dados em Python + Pandas, com foco em decisão de negócio, não só em código.

---

### 🎯 Pergunta de Negócio
Uma empresa de vendas quer saber onde está o dinheiro:
1. Qual produto fatura mais?
2. Qual região traz mais lucro?
3. O faturamento está crescendo ou caindo ao longo dos meses?

### 📂 Dataset
- `datasets/vendas_sinteticas.csv`
- 180 vendas | Colunas: `produto`, `Regiao`, `faturamento`, `Lucro`
- Dados sintéticos para fins de portfólio

### 📈 Principais Resultados
- **Faturamento total:** R$ 285.338,57
- **Lucro total:** R$ 69.904,24
- **Margem média:** 24,5%
- **Produto líder:** Monitor - R$ 82.317,80 - 28,9% do faturamento
- **Região líder:** Sudeste - R$ 68.673,47 - 24,1% do faturamento

### 💡 Insight e Recomendação
**Insight:** O Monitor sozinho responde por quase 29% do faturamento, quase o dobro do 2º colocado (Teclado - R$ 52.997,71). O Sudeste lidera, mas Centro-Oeste (R$ 61.760,56) e Norte (R$ 59.823,92) estão muito próximos.

**Recomendação:** Priorizar estoque e campanha do Monitor no Sudeste e Centro-Oeste, e investigar por que o Nordeste fatura só R$ 41.190,50 - é a menor região, mesmo com o mesmo número de produtos.

### 🛠️ Como rodar
```bash
pip install pandas matplotlib jupyter
### 🛠️ Como rodar
pip install pandas matplotlib jupyter

### 🧰 Tecnologias
Python | Pandas | Matplotlib | Jupyter Notebook | Google Colab

---
Autor: Cristiano Ferreira - Santo André, SP
