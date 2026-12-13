# Fase 3 — Tempo: ritmo, projeção e comparativos

**Squad 137** · **Período:** 23/11/2026 a 05/01/2027 · **Prazo oficial:** 05/01/2027.

## Escopo

Evoluir o painel comercial das fases anteriores para:

- Analisar o realizado acumulado, a meta e a projeção de fechamento por filial, considerando seu calendário de dias úteis.
- Simular uma data de corte sem alterar os filtros de período da página.
- Apresentar comparativos YoY, MoM e YTD, incluindo o tratamento de filiais sem base de comparação.
- Apresentar média móvel de três meses e curva ABC dinâmica de serviços.
- Analisar vendas por dia da semana e semana do mês.
- Identificar vendedores que atingiram metas e apresentar a variação de posição no ranking.
- Responder às nove perguntas oficiais de aprovação.

## Organização das páginas

A Fase 3 acrescenta duas páginas de 1920 × 1080 ao Painel Aurora:

- **Meta e Projeção:** data de corte, cartões mensais e comparativos, gráfico de ritmo, evolução mensal com média móvel e tabela de projeção por filial.
- **Serviços, Dias e Vendedores:** filtros de período, filial e grupo de serviço, cartões de resumo, Pareto, tabela ABC, mapa de calor e ranking de vendedores.

Os pequenos múltiplos por regional e o tooltip por filial permanecem entre os requisitos oficiais.

### Referências visuais

- [Página 1 — Meta e Projeção](https://aulas.educadados.com.br/img/bootcamp/fase-3/pagina-1-meta-e-projecao.svg)
- [Página 2 — Serviços, Dias e Vendedores](https://aulas.educadados.com.br/img/bootcamp/fase-3/pagina-2-servicos-dias-vendedores.svg)

As referências ilustram os requisitos dos visuais. A identidade visual é definida pela squad, e os valores do relatório devem ser obtidos da base de dados.

## Dados e fontes

A fase solicita nove arquivos Excel, sendo `feriados.xlsx` a única nova base. As tabelas necessárias às fases anteriores devem ser preservadas.

Referências:

- [Desafio da Fase 3](Desafio_Fase_3.md).
- [Guia da Fase 3 — Passo a passo e pistas DAX](Guia_Fase_3.md).
- `Roadmap_e_Base_de_Dados.md`.
- `00_dicionario_de_dados.xlsx`.
- [Regras de negócio da Fase 1](../fase-01/regras-de-negocio.md).
- [Modelo de dados da Fase 1](../fase-01/modelo-de-dados.md).
- [Documentação da Fase 2](../fase-02/README.md).

## Modelagem — F03-01

Em 13/12/2026, Stephanne importou a tabela `feriados` (326 registros), validando os tipos de dados, a chave primária, as abrangências e os valores nulos.

A tabela foi mantida desconectada, conforme o guia atualizado da Fase 3. A configuração da tabela `calendario` como tabela de datas e suas ordenações foram conferidas.

Os relacionamentos e as medidas DAX anteriores foram preservados. Os testes de regressão confirmaram a igualdade dos resultados em relação ao PBIX entregue na Fase 2.

Referência: [F03-01 — Issue #40](https://github.com/stephleao/educadados-aurora-squad137/issues/40).

## Acompanhar o trabalho

- [Planejamento da Fase 3](planejamento-fase-03.md).
- [Checklist final de entrega](checklist-entrega.md).
- [Kanban da Squad 137](https://github.com/users/stephleao/projects/7/views/1).
- [Guia geral de colaboração](../GUIA_COLABORACAO.md).
- [Google Drive da equipe](https://drive.google.com/drive/u/0/folders/1VJa4noEcfs4FtKLIBLxVfTSwJWF7dzUr).

As Issues utilizam o prefixo `F03-`. O andamento, as dependências e a conclusão das atividades devem ser consultados no Kanban.
