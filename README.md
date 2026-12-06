# Portfólio de BI, Python, Análise de Dados e QA de Dados

Portfólio de Cristiano Ferreira, com projetos voltados a Business Intelligence, análise de dados com Python e garantia da qualidade de dados.

## Projetos

### Data Quality Pipeline — QA de Dados com Python

Projeto de validação e tratamento da qualidade de dados, utilizando Python e Pandas.

**Objetivos do projeto:**
- Identificar inconsistências nos dados.
- Aplicar regras de validação e tratamento.
- Comparar dados originais e tratados.
- Garantir rastreabilidade dos ajustes.
- Executar testes de qualidade e consistência.

**Implementações:**
- Estrutura de dados nas camadas Bronze e Silver.
- Validação de integridade e quantidade de registros.
- Reconciliação de valores entre as camadas.
- Audit Trail para rastrear alterações.
- Testes funcionais, negativos e de regressão.
- Validação de regras de negócio.

**Resultados da execução:**
- 100 registros processados.
- 4 registros com inconsistências identificadas e ajustadas.
- 7 testes formais de auditoria aprovados.
- 3 cenários de testes negativos aprovados.
- Teste de não regressão aprovado.

Os resultados foram obtidos com uma base sintética e regras demonstrativas.

Notebook: `notebooks/data-quality-pipeline.ipynb`

## Estrutura do repositório

```text
Cristiano-Ferreira-BI/
├── README.md
├── notebooks/
│   └── data-quality-pipeline.ipynb
├── data/
│   └── README.md
└── docs/
    └── regras-de-negocio.md