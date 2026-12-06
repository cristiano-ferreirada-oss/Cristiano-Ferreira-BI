# Data Quality Pipeline — QA de Dados com Python

Projeto de análise e validação da qualidade de dados utilizando Python e Pandas, com foco em integridade, rastreabilidade, reconciliação financeira e testes automatizados.

## Objetivo

Demonstrar a aplicação de práticas de QA em um processo de transformação de dados, validando a consistência das informações entre as camadas Bronze e Silver.

O projeto utiliza uma base de vendas sintética, criada para simular inconsistências e permitir a aplicação de regras de validação.

## Arquitetura do projeto

### Camada Bronze — Dados originais
- Recebimento e preservação dos dados originais.
- Manutenção dos valores sem alterações.
- Utilização como referência para auditoria e comparação.

### Camada Silver — Dados tratados
- Padronização dos nomes das colunas.
- Tratamento de inconsistências identificadas.
- Aplicação de regra simulada para registros em que o lucro é maior ou igual ao faturamento.
- Cálculo do custo total a partir do faturamento e do lucro tratado.

**Observação:** a margem simulada de 15% a 40% é uma regra demonstrativa deste projeto, não uma regra financeira universal ou recomendação para ambientes produtivos.

## Testes de qualidade de dados

Foram desenvolvidas validações automatizadas para verificar:

- Integridade e preservação da quantidade de registros.
- Reconciliação do faturamento entre as camadas.
- Rastreabilidade dos ajustes realizados.
- Consistência das regras de negócio.
- Identificação de valores inválidos e dados ausentes.
- Testes negativos com inserção controlada de defeitos.
- Isolamento dos dados de teste e não regressão.

## Resultados da execução

- 100 registros processados.
- 4 registros com inconsistências identificadas e ajustadas.
- 7 testes formais de auditoria aprovados.
- 3 cenários de testes negativos aprovados.
- Teste de não regressão aprovado.

Os resultados referem-se à execução registrada no notebook e à base sintética utilizada.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Google Colab
- Jupyter Notebook

## Limitações conhecidas

- A base utilizada é sintética.
- A arquitetura implementada contempla as camadas Bronze e Silver; não foi desenvolvida uma camada Gold.
- A rastreabilidade utiliza os índices originais dos registros, sem identificador persistente de negócio.
- As regras de tratamento são demonstrativas e precisam ser validadas com os responsáveis pelo negócio antes de qualquer aplicação produtiva.

## Competências demonstradas

- Data Quality
- QA de Dados
- Testes funcionais e negativos
- Validação de regras de negócio
- Reconciliação de dados
- Rastreabilidade e auditoria
- Python e Pandas
- Documentação técnica

## Autor

Cristiano Ferreira

GitHub: [Cristiano-Ferreira-BI](https://github.com/cristiano-ferreirada-oss/Cristiano-Ferreira-BI)
