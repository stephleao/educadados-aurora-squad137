# Desafio — Fase 3: Tempo: ritmo, projeção e comparativos

**Período:** 23/11/2026 a 05/01/2027  
**Prazo da entrega:** 05/01/2027 (prazo prorrogado)  
**Dificuldade:** 4 de 5  
**Período das perguntas de aprovação:** conforme indicado em cada pergunta

## 1. Contexto: a cena

No dia 20, o Dr. Henrique pergunta a Marina se a rede fechará o mês na meta. Ela percebe que sua planilha de projeção não considera as diferenças entre os calendários das filiais, como os sábados trabalhados em Brasília e os feriados municipais em Salvador, comprometendo as previsões.

## 2. O pedido

Responder **“vamos bater a meta?”** no meio do mês, considerando o calendário real de cada filial, e ampliar a análise temporal e de concentração das vendas.

Criar duas páginas novas de **1920 × 1080**, bem aproveitadas e sem espaço vazio. Regras comuns:

- **Data de corte:** simular o “hoje” em 20/09/2026, embora a base termine em 30/09/2026.
- **Calendário:** considerar os sábados úteis de cada filial e os feriados nacionais, estaduais e municipais.
- **Filiais novas:** exibir “Filial nova” quando não houver base de comparação no ano anterior, sem crescimento infinito nem em branco.
- **Valores e metas:** vendas em valor líquido; meta da filial no nível Produto e meta do vendedor no nível Vendedor. A curva ABC utiliza o valor bruto dos itens.

### 2.1. O que a tela precisa ter

1. filtro "Hoje (data de corte)" com 20/09/2026 escolhido
2. acumulado × meta
3. projeção de fechamento por filial usando os dias úteis da própria filial
4. YoY, MoM e YTD
5. média móvel de 3 meses
6. curva ABC de serviços
7. vendas por dia da semana
8. ranking de vendedores com variação de posição
9. tratamento de filiais novas

## 3. Requisitos do relatório

### 3.1. Visuais solicitados

#### Página 1 — Meta e Projeção (1920 × 1080)

**Responde:** Vamos bater a meta de setembro? E a rede está crescendo?

| Visual | Pergunta | O que usar e como fazer |
| --- | --- | --- |
| 1. Filtro "Hoje (data de corte)" | Que dia é "hoje" para o painel? | Tabela de datas desconectada (guia, passo 5). Segmentador de seleção única, lista suspensa, no topo, com 20/09/2026 escolhido. Vendas até o corte e projeção para o restante do mês; os números do mês respondem à seleção. |
| 2. Cartões do mês | Quanto já vendemos, quanto falta e vamos chegar na meta? | Um cartão por medida, lado a lado no topo: vendas até o corte, meta do mês, % da meta, projeção de fechamento e ritmo necessário (passos 4 e 6). Projeção vermelha abaixo da meta e verde acima, por formatação condicional da cor do valor. |
| 3. Cartões de comparação | A rede está vendendo mais ou menos do que antes? | Um cartão por percentual: YoY, MoM e YTD (passo 7). Verde para positivo e vermelho para negativo. Indicar abaixo do número os períodos comparados (ex.: set/26 × set/25). |
| 4. Gráfico de ritmo do mês | Em que ritmo estamos e onde vamos chegar no fim do mês? | Gráfico de linhas, `calendario[dia]` no eixo, acumulado diário até o corte, linha da meta do mês e projeção tracejada do corte até o último dia. A posição final da projeção em relação à meta indica se a filial ou rede fecha na meta. |
| 5. Vendas por mês com média móvel | A tendência das vendas é de alta ou de queda? | Gráfico de linhas e colunas: `calendario[mes_abreviado]` no eixo, ordenado pelo número do mês; colunas de vendas de 2026 e do ano anterior, linha da média móvel de 3 meses (passo 8). Filtrar janeiro a setembro. |
| 6. Tabela por filial | Quais filiais vão bater a meta e quais estão crescendo? | `filiais[nome_abreviado]` nas linhas; dias úteis decorridos de total do mês, acumulado, projeção, meta, se fecha na meta e YoY. Setas verde/vermelha em "Na meta?", cor no YoY e texto "Filial nova" sem venda anterior. Ordenar pela projeção decrescente. |

#### Página 2 — Serviços, Dias e Vendedores (1920 × 1080)

**Responde:** O que sustenta as vendas, quando a rede vende mais e quem está subindo?

| Visual | Pergunta | O que usar e como fazer |
| --- | --- | --- |
| 1. Filtros e cartões | Qual o resumo da página em poucos números? | Segmentadores de período, filial e grupo de serviço no topo. Cartões abaixo: quantidade de serviços classe A, valor vendido da classe A, dia da semana que mais vende, quantidade de vendedores que bateram a meta em todos os meses e maior subida no ranking. Todos respondem aos filtros. |
| 2. Gráfico de Pareto | Quais serviços sustentam 80% das vendas? | Gráfico de linhas e colunas: `servicos[servico]` no eixo, valor bruto dos itens (`itens_venda[valor_total]`) nas colunas em ordem decrescente, % acumulado na linha. Cores das colunas por classe ABC e linha constante em 80% (passos 9 e 10). |
| 3. Tabela ABC | Em que classe está cada serviço? | Tabela ao lado do Pareto, na mesma ordem decrescente: serviço, valor, % do total, % acumulado e classe. Permite contar os serviços da classe A. |
| 4. Mapa de calor por dia da semana | Em que dia da semana a rede vende mais? | Matriz: `calendario[dia_semana_nome]` nas linhas, ordenado por `calendario[dia_semana_numero]`; mês ou semana do mês (calculada a partir de `calendario[dia]`) nas colunas; vendas nos valores. Escala de cor de fundo: quanto mais escuro, mais vendas. |
| 5. Ranking de vendedores | Quem está subindo e quem está caindo no ranking? | `vendedores[nome]` e filial nas linhas; vendas do mês, meta do vendedor, % da meta, posição no mês e variação contra o mês anterior (passo 11). Ordenar pela posição; ícones na variação: seta verde para subida, vermelha para queda e traço para estabilidade. |

#### Desafios de visual (lista oficial)

- [ ] Gráfico de ritmo do mês: acumulado diário realizado, linha da meta distribuída pelos dias úteis e projeção até o último dia.
- [ ] Pareto da curva ABC: colunas por serviço, linha do percentual acumulado e a marca dos 80%.
- [ ] Mapa de calor de vendas por dia da semana e semana do mês, com formatação condicional.
- [ ] Pequenos múltiplos por regional comparando o ano atual com o anterior.
- [ ] Ranking de vendedores com setas e cores de subida e queda de posição.
- [ ] Tooltip de página por filial com dias úteis do mês, dias decorridos, projeção e ritmo necessário.
- [ ] Filiais novas sinalizadas na tela (sem base de comparação), em vez de aparecerem com crescimento infinito ou em branco.

### 3.2. Desafios de DAX

1. Vendedores que bateram a meta em todos os meses do ano: medida que conta os meses batidos e compara com os meses com meta.
2. Dias úteis por filial calculados em medida, cruzando calendário, feriados (nacional, estadual e municipal) e o sábado útil de cada filial, sem coluna fixa de dia útil por filial.
3. Data de corte em tabela desconectada: todas as medidas de acumulado, ritmo e projeção respondem ao seletor, sem alterar o filtro de período da página.
4. YoY em duas versões: total da rede e "mesmas filiais" (só as que já vendiam no mesmo mês do ano anterior), com a diferença entre as duas explicada na tela.
5. YTD, MoM e média móvel de 3 meses com funções de inteligência de tempo, tratando meses sem venda e o mês incompleto.
6. Curva ABC com ranking e percentual acumulado feitos em medida, de modo que as classes A, B e C mudem conforme o filtro de filial e de período.
7. Variação de posição no ranking de vendedores: posição do mês, posição do mês anterior e quantas posições subiu ou desceu.
8. Ritmo necessário: quanto a filial precisa vender por dia útil restante para fechar o mês na meta.

### 3.3. Exemplos de referência

As imagens mostram o que cada visual precisa entregar, não como ele deve ficar. A squad cria sua identidade visual; os valores são ilustrativos e os números do painel vêm da base.

- [Página 1 — Meta e Projeção](https://aulas.educadados.com.br/img/bootcamp/fase-3/pagina-1-meta-e-projecao.svg): filtro de corte em destaque; números do mês até o corte; dias úteis específicos por filial e indicação de filial nova.
- [Página 2 — Serviços, Dias e Vendedores](https://aulas.educadados.com.br/img/bootcamp/fase-3/pagina-2-servicos-dias-vendedores.svg): Pareto decrescente, referência de 80% e setas de variação no ranking.

## 4. Dados da Fase 3

### 4.1. Arquivos necessários

Esta fase utiliza **9 arquivos Excel**: 1 novo arquivo da Fase 3 e 8 arquivos da Fase 1.

| Nº | Arquivo | Fase de origem | Nº | Arquivo | Fase de origem |
| ---: | --- | --- | ---: | --- | --- |
| 1 | `feriados.xlsx` | **Fase 3** | 6 | `filiais.xlsx` | Fase 1 |
| 2 | `vendas.xlsx` | Fase 1 | 7 | `cidades.xlsx` | Fase 1 |
| 3 | `itens_venda.xlsx` | Fase 1 | 8 | `vendedores.xlsx` | Fase 1 |
| 4 | `metas_valor.xlsx` | Fase 1 | 9 | `servicos.xlsx` | Fase 1 |
| 5 | `calendario.xlsx` | Fase 1 | | | |

**Arquivo de referência:** `00_dicionario_de_dados.xlsx`.

**Nota:** a tabela apresenta somente os arquivos solicitados para a Fase 3. As demais bases das fases anteriores continuam disponíveis no projeto.

### 4.2. Particularidades da Fase 3

Seguir as orientações gerais de preparação e importação do documento **Roadmap e Base de Dados** (`Roadmap_e_Base_de_Dados.md`).

- No `00_dicionario_de_dados.xlsx`, filtrar a coluna **“A partir da”** por **Fase 3** para identificar as novidades desta etapa, mantendo as tabelas das fases anteriores necessárias ao modelo.
- Importar `feriados.xlsx` e conferir os tipos de dados. **Manter `feriados` sem relacionamentos**, conforme o novo guia (passo 3), ainda que o dicionário anterior liste ligações com calendário e cidades.
- Marcar `calendario` como tabela de datas, pela coluna `data`, e conferir a ordenação dos dias da semana.
- Criar a tabela desconectada de data de corte com datas de 2024 a 30/09/2026.

[Abrir a pasta dos dados](https://drive.google.com/drive/folders/1r67J4QuS4i4EjbVqPbyy0Vq4AzsKZgd8?usp=sharing) · [Passo a passo completo e dicionário na Base de dados](https://aulas.educadados.com.br/bootcamp/base-de-dados).

### 4.3. Guia técnico

Consultar o [Guia da Fase 3 — passo a passo e pistas DAX](Guia_Fase_3.md) para a sequência de implementação, as funções sugeridas e os testes de conferência.

## 5. Perguntas de aprovação

Os períodos de análise variam conforme cada pergunta. O guia orienta responder com o seletor em 20/09/2026.

| Nº | Pergunta | Formato esperado da resposta |
| ---: | --- | --- |
| 1 | Quantos vendedores bateram a meta de valor em todos os meses de janeiro a setembro de 2026? | **um número.** |
| 2 | Quantos dias úteis teve setembro/2026 para a filial 1 e para a filial 4, segundo o calendário de cada uma? | **dois números.** Dia útil = não é domingo, não é feriado nacional, estadual ou municipal da filial, e só conta sábado se a filial tiver `sabado_dia_util = Sim`. |
| 3 | Com 'hoje' em 20/09/2026, qual a projeção de fechamento de setembro/2026 em valor líquido da filial 1 e ela fecha acima ou abaixo da meta? | **valor em R$ e acima ou abaixo.** Projeção = realizado até a data de corte ÷ dias úteis decorridos × dias úteis do mês, pelo calendário da filial. |
| 4 | Qual a variação percentual do valor líquido da rede em setembro/2026 contra setembro/2025 (YoY) e contra agosto/2026 (MoM)? | **dois percentuais com uma casa decimal.** |
| 5 | Em quais meses de 2025 a rede ficou abaixo da meta total de valor? | **lista de meses.** |
| 6 | Entre as filiais que já vendiam em setembro/2025, qual teve o maior crescimento percentual YoY em setembro/2026? | **filial e percentual.** |
| 7 | Qual foi o valor líquido acumulado da rede de janeiro a setembro de 2026 e a variação percentual contra o mesmo período de 2025? | **valor em R$ e percentual com uma casa decimal.** |
| 8 | Em 2025, quantos serviços respondem por 80% do valor total vendido da rede, ordenando do maior para o menor? | **um número.** Use o valor bruto dos itens (`valor_total`). |
| 9 | Qual a média móvel de 3 meses (julho, agosto e setembro/2026) do valor líquido vendido pela rede? | **valor em R$.** |

## 6. Pontos de atenção da squad

As observações abaixo são de revisão interna, não novos requisitos oficiais.

- O guia classifica A pelo acumulado até 80%, B até 95% e C acima de 95%. A pergunta 8 pede quantos serviços respondem por 80%: quando um serviço cruza o limite, a quantidade mínima para alcançar 80% pode diferir da contagem de classe A. Validar a interpretação com o suporte, sem alterar silenciosamente a regra oficial.
- A Página 1 usa o corte para simular o mês; as perguntas 4, 6, 7 e 9 mencionam setembro/2026 ou janeiro a setembro, sem explicitar se os comparativos devem terminar no dia 20. O passo 12 orienta manter o seletor em 20/09/2026. Confirmar o período esperado e preservar a possibilidade de conferir o mês completo.
- Os pequenos múltiplos e o tooltip continuam na lista oficial de desafios de visual. Para o mapa de calor, utilizar semana do mês atende tanto à descrição detalhada quanto à lista de desafios.
