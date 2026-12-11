# Planejamento — Fase 3 | Squad 137

**Início:** 29/11/2026  
**Meta de desenvolvimento:** a redefinir  
**Meta de entrega:** a redefinir  
**Prazo oficial:** 05/01/2027

O escopo e as fontes de dados estão no [README da Fase 3](README.md). A execução, as dependências, os responsáveis, os revisores e os campos de acompanhamento ficam nas [Issues do Kanban](https://github.com/users/stephleao/projects/7/views/1), na milestone `Fase 3`, com identificação `F03-*`.

A distribuição das tarefas será definida pela squad, considerando a disponibilidade dos integrantes e as dependências técnicas.

## Cronograma

O cronograma abaixo é o planejamento original, mantido como referência histórica. Com a prorrogação para 05/01/2027 e a revisão do escopo (23 Issues, 66 pontos), as datas internas serão redefinidas pela squad conforme a disponibilidade e o andamento real.

| Data | Entrega esperada | Issues |
| --- | --- | --- |
| **29/11** | Alinhar responsabilidades, preparar o modelo, planejar o layout e iniciar os cálculos independentes | `F03-01`, `F03-02`, `F03-06`, `F03-07`, `F03-09` a `F03-12` |
| **30/11–02/12** | Desenvolver, testar e integrar as medidas DAX | `F03-03` a `F03-11` |
| **01–03/12** | Construir os visuais e integrar as contribuições conforme as dependências | `F03-13` a `F03-18` |
| **03/12** | Concluir o desenvolvimento, configurar segmentações e interações | `F03-19` |
| **04/12** | Conferência coletiva e validação das nove perguntas de aprovação | `F03-20`, `F03-21` |
| **05/12** | Corrigir divergências, repetir testes e aprovar a versão final | `F03-20`, `F03-21` |
| **06/12** | Publicar, testar os links e realizar a entrega oficial | `F03-22` |
| **07/12** | Contingência e prazo oficial anterior | — |

A documentação (`F03-23`) deve ser atualizada progressivamente durante o desenvolvimento.

A Fase 3 parte do PBIX integrado e validado da Fase 2. A implementação do calendário por filial e das medidas de ritmo e projeção constitui a principal sequência de dependências. As demais frentes devem avançar em paralelo.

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
