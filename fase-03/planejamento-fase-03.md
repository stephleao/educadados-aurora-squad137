# Planejamento — Fase 3 | Squad 137

**Reunião de alinhamento:** 12/12/2026  
**Início do desenvolvimento:** 13/12/2026  
**Meta de conclusão dos cálculos:** 20/12/2026  
**Meta de construção dos visuais:** 23/12/2026  
**Meta de integração e validação inicial:** 30/12/2026  
**Meta de entrega:** 04/01/2027  
**Prazo oficial:** 05/01/2027

O escopo e as fontes de dados estão no [README da Fase 3](README.md). A execução, as dependências, os responsáveis, os revisores e os campos de acompanhamento ficam nas [Issues do Kanban](https://github.com/users/stephleao/projects/7/views/1), na milestone `Fase 3`, com identificação `F03-*`.

A distribuição das tarefas será definida pela squad, considerando a disponibilidade dos integrantes e as dependências técnicas.

## Cronograma

O planejamento considera 23 Issues, totalizando 66 pontos de esforço, e o prazo oficial prorrogado para 05/01/2027.

### Preparação e cálculos

| Issue | Atividade | Início | Conclusão prevista |
| --- | --- | --- | --- |
| F03-01 | Modelagem de feriados | 13/12 | 14/12 |
| F03-02 | Data de corte | 13/12 | 14/12 |
| F03-03 | Dias úteis por filial | 15/12 | 16/12 |
| F03-04 | Acumulado e meta proporcional | 17/12 | 18/12 |
| F03-05 | Projeção e ritmo necessário | 19/12 | 20/12 |
| F03-06 | YoY e filiais novas | 13/12 | 16/12 |
| F03-07 | MoM e YTD | 13/12 | 15/12 |
| F03-08 | Média móvel | 16/12 | 17/12 |
| F03-09 | Vendedores que atingiram metas | 13/12 | 16/12 |
| F03-10 | Ranking de vendedores | 17/12 | 19/12 |
| F03-11 | Curva ABC dinâmica | 13/12 | 17/12 |

### Visual

| Issue | Atividade | Início | Conclusão prevista |
| --- | --- | --- | --- |
| F03-12 | Layout das duas páginas | 13/12 | 15/12 |
| F03-13 | Cartões e gráfico de ritmo | 21/12 | 23/12 |
| F03-14 | Tabela e tooltip de filiais | 21/12 | 23/12 |
| F03-15 | Comparativos e pequenos múltiplos | 18/12 | 22/12 |
| F03-16 | Pareto, tabela e cartões ABC | 18/12 | 21/12 |
| F03-17 | Mapa de calor e cartão | 16/12 | 18/12 |
| F03-18 | Ranking visual e cartões | 20/12 | 23/12 |
| F03-19 | Segmentações e interações | 26/12 | 28/12 |

### Validação e entrega

| Issue | Atividade | Início | Conclusão prevista |
| --- | --- | --- | --- |
| F03-20 | Nove perguntas de aprovação | 29/12 | 30/12 |
| F03-21 | Conferência coletiva e regressão | 29/12 | 03/01 |
| F03-22 | Publicação e entrega | 04/01 | 04/01 |
| F03-23 | Documentação técnica | 13/12 | 04/01 |

### Marcos e disponibilidade

- **12/12:** reunião para distribuição de responsabilidades e revisão do cronograma.
- **18 a 20/12:** indisponibilidade de Stephanne, sem interrupção das atividades dos demais integrantes.
- **20/12:** conclusão prevista dos cálculos principais.
- **21/12:** conferência do andamento e identificação de impedimentos.
- **23/12:** conclusão prevista da construção dos visuais.
- **24 e 25/12:** recesso previsto.
- **26 a 28/12:** integração das contribuições, configuração de filtros e interações.
- **29 e 30/12:** validação das perguntas de aprovação e conferência coletiva.
- **31/12 e 01/01:** recesso previsto.
- **02 e 03/01:** correções, testes de regressão e aprovação final.
- **04/01:** publicação, teste dos links e entrega oficial.
- **05/01:** contingência e prazo oficial.

Não serão planejadas atividades obrigatórias nos dias de recesso. As datas representam janelas de execução e deverão ser ajustadas conforme a disponibilidade dos responsáveis e o andamento real das Issues.

### Dependências e integração

A Fase 3 parte do PBIX integrado e validado da Fase 2.

A principal sequência de dependências é:

`F03-01` e `F03-02` → `F03-03` → `F03-04` → `F03-05` → `F03-13` e `F03-14` → `F03-19` → `F03-20` e `F03-21` → `F03-22`.

As demais frentes devem avançar em paralelo, respeitando suas dependências.

As medidas devem ser conferidas individualmente antes da construção dos visuais correspondentes. A integração das contribuições deve ocorrer progressivamente, respeitando as regras do guia de colaboração e evitando a edição simultânea do PBIX principal.

A documentação (`F03-23`) deve ser atualizada durante todo o desenvolvimento.

Os responsáveis e revisores serão definidos pela squad na reunião de alinhamento.

## Organização do painel

A Fase 3 acrescenta duas páginas de 1920 × 1080: **Meta e Projeção** e **Serviços, Dias e Vendedores**. Os visuais e referências estão no [README da Fase 3](README.md).

A organização das páginas, dos filtros e da navegação será definida na `F03-12`, utilizando o [layout de referência no Figma](https://www.figma.com/design/LDOblJJ8KxFQ2SlVE4ycEh/Educadados---Aurora?node-id=22-7436).

As funcionalidades das fases anteriores devem ser preservadas.

## Regras técnicas que exigem atenção

- **Modelagem:** manter `feriados` desconectada, conforme o guia atualizado da Fase 3, que diverge do dicionário original nesse ponto. Marcar `calendario` como tabela de datas pela coluna `data`. Preservar os demais relacionamentos, salvo alteração tecnicamente justificada.
- **Dias úteis:** calcular em medida por filial, considerando domingos, sábados úteis e feriados nacionais, estaduais e municipais. Consolidar os resultados da rede filial por filial.
- **Data de corte:** utilizar tabela desconectada de 01/01/2024 a 30/09/2026, com seleção inicial em 20/09/2026.
- **Metas:** utilizar o nível Produto para filiais e o nível Vendedor para vendedores. Preservar a meta mensal integral.
- **Projeção:** realizado até o corte ÷ dias úteis decorridos × dias úteis do mês. A projeção da rede corresponde à soma das projeções das filiais.
- **Ritmo necessário:** (meta do mês − vendas até o corte) ÷ dias úteis restantes.
- **Comparativos temporais:** respeitar os períodos equivalentes e o limite da base, de 30/09/2026. Apresentar YoY total e mesmas filiais, sinalizando “Filial nova” quando não houver vendas no período anterior.
- **Média móvel:** somar as vendas do mês atual e dos dois anteriores e dividir por três.
- **Curva ABC:** utilizar `itens_venda[valor_total]`, respeitando os filtros. Classificar pelo percentual acumulado: A até 80%, B até 95% e C acima de 95%.
- **Vendedores:** comparar meses com metas cadastradas e meses atingidos. Para a aprovação, considerar janeiro a setembro/2026. A variação no ranking corresponde à posição anterior menos a atual.

A interpretação da quantidade de serviços necessária para alcançar 80%, os períodos de comparação perante a data de corte e os tratamentos de empates devem ser conferidos e registrados nas Issues correspondentes.

## Validação e entrega

O painel deve permitir responder às nove perguntas oficiais, respeitando os períodos e formatos definidos no desafio.

A conferência dos cálculos e dos requisitos deve ocorrer durante o desenvolvimento e ser consolidada na `F03-20` e na `F03-21`.

Utilizar o [checklist final de entrega](checklist-entrega.md) para acompanhar a validação dos requisitos e a publicação.

As regras de armazenamento, integração, revisão independente e uso do GitHub estão no [guia de colaboração](../GUIA_COLABORACAO.md).

**Prazo oficial:** 05/01/2027.
