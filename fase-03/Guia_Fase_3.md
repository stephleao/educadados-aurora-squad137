# Guia da Fase 3 — Passo a passo e pistas DAX

Material de apoio ao [Desafio da Fase 3](Desafio_Fase_3.md), organizado a partir do guia oficial. Siga os 12 passos em ordem: cada etapa utiliza resultados das anteriores. As pistas indicam funções, não medidas prontas. Consulte [Microsoft Learn](https://learn.microsoft.com/pt-br/dax/) ou [DAX Guide](https://dax.guide/). Os resultados devem vir da base real.

## 1. Entender o calendário de cada filial

Os dias úteis de cada filial dependem de quatro bases:

| Arquivo | Informação necessária |
| --- | --- |
| `calendario.xlsx` | Datas de 2024 a 2026 e dias da semana. |
| `feriados.xlsx` | `abrangencia`: Nacional (todas as filiais), Estadual (mesma `uf`) ou Municipal (mesmo `codigo_cidade`). |
| `filiais.xlsx` | `sabado_dia_util` (Sim ou Não), `codigo_cidade` e `data_inauguracao`. |
| `cidades.xlsx` | `uf` da cidade, necessária para identificar os feriados estaduais. |

Em setembro/2026, Salvador teve um feriado municipal que Brasília não teve. Os calendários das duas filiais, portanto, são diferentes.

## 2. Cuidado com a coluna `calendario[dia_util]`

A coluna exclui sábados, domingos e feriados nacionais, mas não considera sábados trabalhados nem feriados estaduais e municipais. Utilize-a apenas na visão geral da rede; para projeções, use a medida por filial do passo 4.

## 3. Preparar o modelo

**Power Query:** definir como Data as colunas `calendario[data]`, `vendas[data]`, `feriados[data]` e `metas_valor[mes]`. Definir os códigos como Número inteiro, preservando os valores nulos de `feriados[codigo_cidade]` nos feriados nacionais e estaduais.

**Relacionamentos a conferir:**

- `calendario[data]` com `vendas[data]` e `metas_valor[mes]`;
- `filiais` com `vendas` e `metas_valor`;
- `vendedores` com `vendas` e `metas_valor`;
- `servicos` com `itens_venda`;
- `vendas` com `itens_venda`, por `codigo_venda`;
- `cidades` com `filiais`, por `codigo_cidade`.

**Importante:** manter `feriados` desconectada, pois será consultada dentro da medida de dias úteis. Preservar os relacionamentos anteriores que não precisem de alteração.

Em **Ferramentas de tabela > Marcar como tabela de datas**, selecionar `calendario[data]`. Classificar `calendario[dia_semana_nome]` por `calendario[dia_semana_numero]`.

**Medidas de base:** Vendas (soma de `vendas[valor_liquido]`), Meta Filial (nível Produto) e Meta Vendedor (nível Vendedor). Somar todos os níveis multiplica a meta. Esses nomes são referências conceituais do guia, não uma exigência de renomear medidas existentes.

**Pistas DAX:** `SUM` para somar valores; `CALCULATE` para aplicar o filtro do nível da meta.

## 4. Calcular os dias úteis da filial

1. Identificar a filial no contexto e obter sua cidade, UF e regra de sábado.
2. Selecionar os feriados nacionais, estaduais da UF e municipais da cidade.
3. Filtrar os dias do período, excluindo domingos, sábados não trabalhados e os feriados selecionados.
4. Contar os dias restantes.

Para a rede, calcular filial por filial e somar os resultados.

**Pistas DAX:**

- `VAR` e `RETURN`: armazenar e utilizar os resultados intermediários.
- `SELECTEDVALUE`: obter os atributos da filial no filtro.
- `LOOKUPVALUE`: buscar a UF em `cidades`.
- `FILTER` com `ALL`: selecionar os feriados aplicáveis.
- `WEEKDAY(data, 2)`: segunda-feira = 1 e domingo = 7.
- `IN`: verificar se a data pertence à lista de feriados.
- `COUNTROWS` com `FILTER` e `VALUES`: contar os dias válidos.
- `SUMX` com `VALUES`: consolidar por filial.

**Conferência:** matriz com filiais nas linhas e setembro/2026 no filtro. Brasília e Salvador devem apresentar quantidades diferentes.

## 5. Criar a data de corte

Em **Modelagem > Nova tabela**, criar uma tabela de datas de 01/01/2024 a 30/09/2026, sem relacionamentos. Inserir sua coluna de data em um segmentador de seleção única e escolher 20/09/2026.

A tabela não filtra o modelo diretamente: as medidas leem a data escolhida, preservando o filtro de período da página.

**Pistas DAX:** `CALENDAR` para criar a tabela; `MAX` para ler a data selecionada.

## 6. Calcular acumulado, projeção e ritmo necessário

| Indicador | Lógica |
| --- | --- |
| Vendas até o corte | Vendas do primeiro dia do mês até o corte. |
| Dias úteis decorridos | Dias úteis do primeiro dia até o corte. |
| Dias úteis do mês | Dias úteis do primeiro ao último dia do mês. |
| Projeção de fechamento | Vendas até o corte ÷ dias úteis decorridos × dias úteis do mês. |
| Ritmo necessário | (Meta do mês − vendas até o corte) ÷ (dias úteis do mês − dias úteis decorridos). |

A projeção da rede é a soma das projeções individuais das filiais.

**Pistas DAX:** `DATESBETWEEN` para delimitar o período; `EOMONTH(data, 0)` para o último dia do mês e `EOMONTH(data, -1) + 1` para o primeiro; `CALCULATE` para aplicar o período às medidas; `DIVIDE` para tratar divisão por zero.

## 7. Calcular os comparativos temporais

Usar a medida de vendas com o período deslocado ou acumulado. Variação percentual = (atual − anterior) ÷ anterior.

| Comparativo | Pistas DAX |
| --- | --- |
| YoY — mesmo período do ano anterior | `SAMEPERIODLASTYEAR` |
| MoM — mês anterior | `DATEADD` com `-1` e `MONTH` |
| YTD — acumulado do ano | `TOTALYTD` ou `DATESYTD` |

**Cuidados:**

- O calendário termina em 31/12/2026, mas as vendas terminam em 30/09/2026. Limitar os meses até setembro para não comparar nove meses de 2026 com doze de 2025.
- Exibir “Filial nova” quando não houver venda no ano anterior (`ISBLANK` e `IF`). Na versão YoY mesmas filiais, considerar somente as que vendiam no mesmo mês do ano anterior (`FILTER` com `VALUES`).

## 8. Calcular a média móvel de 3 meses

Somar as vendas do mês selecionado e dos dois anteriores e dividir por três. Exibir a média junto às vendas mensais para suavizar oscilações e evidenciar a tendência.

**Pistas DAX:** `DATESINPERIOD` para o intervalo de três meses; `MAX` para obter a última data do mês no contexto.

## 9. Entender a curva ABC e o Pareto

A regra de Pareto (80/20) indica que poucos itens costumam concentrar grande parte do resultado. A curva ABC ajuda a priorizar serviços e identificar riscos de concentração.

| Classe | Percentual acumulado | Significado |
| --- | --- | --- |
| A | Até 80% | Serviços de maior peso, prioritários para agenda, materiais e campanhas. |
| B | Acima de 80% até 95% | Serviços importantes, com menor peso. |
| C | Acima de 95% | Demais serviços. |

O Pareto combina colunas de valor em ordem decrescente e uma linha de percentual acumulado até 100%, com referência em 80%.

## 10. Calcular a curva ABC e montar o Pareto

### Exemplo ilustrativo

Valores fictícios, em R$ mil, apenas para entender a lógica (total de R$ 100 mil).

| Serviço | Valor | % do total | % acumulado | Classe |
| --- | ---: | ---: | ---: | --- |
| Implante | 50 | 50% | 50% | A |
| Ortodontia | 25 | 25% | 75% | A |
| Prótese | 12 | 12% | 87% | B |
| Clareamento | 8 | 8% | 95% | B |
| Limpeza | 5 | 5% | 100% | C |

### Medidas, em ordem de implementação

Usar o valor bruto dos itens, `itens_venda[valor_total]`, e manter a classificação dinâmica conforme os filtros.

1. **Valor do serviço:** somar `itens_venda[valor_total]`.
2. **Total geral:** somar os serviços, ignorando o serviço da linha e respeitando os filtros da página.
3. **% do total:** valor do serviço ÷ total geral.
4. **Valor acumulado:** somar os valores dos serviços que venderam igual ou mais que o serviço da linha.
5. **% acumulado:** valor acumulado ÷ total geral.
6. **Classe:** aplicar os limites do passo 9.

**Pistas DAX:**

- `RANKX` com `ALLSELECTED`: posição do serviço.
- `SUMX` com `FILTER`: valor acumulado.
- `CALCULATE` com `ALLSELECTED(servicos[servico])`: total geral respeitando os filtros.
- `SWITCH` com `TRUE()`: classificação ABC.
- `COUNTROWS` com `FILTER` e `VALUES(servicos[servico])`: quantidade de serviços classe A.

### Montar o visual no Power BI

1. Selecionar **Gráfico de linhas e colunas clusterizadas**.
2. Eixo X: `servicos[servico]`; eixo Y das colunas: valor do serviço; eixo Y da linha: % acumulado.
3. Nos três pontos do visual, usar **Classificar eixo** pelo valor decrescente.
4. Em **Colunas > Cores > fx**, configurar as cores das classes por regras ou medida de cor.
5. No painel **Análise**, adicionar linha constante de `0,8` no eixo da linha (ou medida constante como segunda linha).
6. Configurar o eixo da linha de 0% a 100%.

**Conferência:** montar tabela com serviço, valor, % do total, valor acumulado, % acumulado e classe, em ordem decrescente. O % do total deve somar 100%, o acumulado deve crescer até 100% e as classes devem aparecer em blocos. Se todas as linhas exibirem 100%, conferir o filtro do total geral; se o acumulado repetir o % individual, conferir a soma dos serviços maiores. Contar as linhas A ou utilizar o cartão de quantidade de serviços classe A.

A contagem da classe A pode diferir da quantidade mínima necessária para alcançar 80%; consultar os pontos de atenção no documento do desafio.

## 11. Analisar metas e ranking de vendedores

**Meta em todos os meses:** contar, mês a mês, os meses em que as vendas foram iguais ou superiores à meta e comparar com a quantidade de meses com meta. Para a aprovação, filtrar janeiro a setembro/2026: há metas até dezembro, mas vendas somente até setembro.

**Variação no ranking:** posição anterior − posição atual. Resultado positivo indica subida, negativo indica queda e zero indica estabilidade. Usar setas e cores no visual.

**Pistas DAX:**

- `SUMX` com `VALUES(calendario[ano_mes])`: percorrer os meses.
- `IF`: comparar vendas e meta do vendedor.
- `COUNTROWS` com `FILTER` e `VALUES(vendedores[codigo_vendedor])`: contar vendedores que bateram todos os meses.
- `RANKX` com `ALLSELECTED`: posição no mês.
- `DATEADD` com `-1` e `MONTH`: vendas do mês anterior para o ranking anterior.

## 12. Conferir antes da entrega

- Validar os números em uma matriz simples, com filial nas linhas e mês no filtro, antes de montar os visuais.
- Exibir um cartão com a data de corte selecionada no topo da página.
- Responder às perguntas de aprovação com o seletor em 20/09/2026, observando os períodos solicitados e os pontos de atenção do desafio.

Suporte do curso: WhatsApp (83) 98118-9318.
