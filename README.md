# analise-risco-credito
Análise de risco de crédito de uma carteira de empréstimos com Python, SQL, Excel e Power BI.

> Projeto em andamento.

## Contexto

Neste projeto simulo o trabalho de um analista de dados em um banco: analisar uma carteira de empréstimos para entender quais perfis de clientes têm maior risco de inadimplência.

## Objetivo

Limpar e analisar os dados, responder perguntas de negócio e apresentar os resultados em um dashboard, com recomendações para a tomada de decisão.

## Perguntas de negócio

1. Qual é a taxa de inadimplência geral da carteira?
2. Como ela varia por faixa de renda, faixa etária, finalidade do empréstimo e nota de risco?
3. Existe relação entre o valor do empréstimo em relação à renda e a inadimplência?
4. Quais perfis concentram mais risco e quais são os melhores pagadores?
5. Se o banco endurecesse uma regra de aprovação, quantos clientes ficariam de fora e quanta inadimplência seria evitada?

## Base de dados

- **Nome:** Credit Risk Dataset
- **Autor:** laotse (Kaggle)
- **Link:** (https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- **Licença:** CC0 (domínio público)
- **Tamanho:** 32581 rows × 12 columns

## Ferramentas

- **Python (pandas, numpy, matplotlib, seaborn):** limpeza, análise e gráficos
- **SQL:** consultas para responder às perguntas de negócio
- **Excel:** tabelas dinâmicas e resumo
- **Power BI:** dashboard final

## Limpeza dos dados

| Problema | Quantidade | Decisão |
|---|---|---|
| Linhas duplicadas | 165 | Removidas |
| Idade acima de 100 anos | 5 | Removidas (valores impossíveis) |
| Tempo de emprego de 123 anos | 2 | Removidas (valores impossíveis) |

## Etapas do projeto

- [x] Carregamento e limpeza dos dados
- [ ] Análise exploratória
- [ ] Consultas em SQL
- [ ] Score de risco
- [ ] Resumo no Excel
- [ ] Dashboard no Power BI
- [ ] Resultados e recomendações

## Autor

Samuel, estudante de Inteligência Artificial | [LinkedIn] (www.linkedin.com/in/samuel-alexandre-067406336)
