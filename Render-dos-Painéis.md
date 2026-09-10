[Início](Home) › Módulos › Render dos painéis

# Render dos painéis

> Os oito renderizadores chamados por `renderAll()`. Cada um recebe as mesmas `rows` filtradas e
> repinta seu painel. Aqui, o que cada um desenha, com que dados e as decisões de formatação.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1588–L2106 |
| **Páginas relacionadas** | [Estado e render](Estado-e-Render) · [Estatística](Estatística) · [Projeção e mapa](Projeção-e-Mapa) |

## Sumário

- [renderAll — orquestrador](#renderall--orquestrador)
- [KPIs](#kpis) · [Mapa](#mapa) · [Estatística descritiva](#estatística-descritiva)
- [Correlação](#correlação) · [Dispersão](#dispersão) · [Ranking](#ranking)
- [Continentes](#continentes) · [Tabela](#tabela)
- [Formatação numérica](#formatação-numérica)

## renderAll — orquestrador

`index.html` L1588. Chama `filtered()` uma vez e passa `rows` aos oito renderizadores + tags,
faixa e `chatSyncCtx()`. Ver [Estado e render](Estado-e-Render).

## KPIs

[`renderKPIs(rows)`](Referência-de-Funções#renderkpis) — L1604. Sete tiles a partir de
`describe(metricValues(m, rows))`: nº de países, **Média** (tile *hero*), Soma, Mediana, Máx, Mín,
Desvio-padrão (com CV no rótulo). Máx/Mín mostram o país líder e contam empates (`withTies`). Os
valores animam com [`countUp`](Referência-de-Funções#countup). Recria o DOM só se o número de tiles muda.

## Mapa

[`renderMap(rows)`](Referência-de-Funções#rendermap) — L1666. Detalhado em
[Projeção e mapa](Projeção-e-Mapa#montagem-e-interação-do-mapa). Resumo: indexa por `canonK`,
calcula quebras (quantis/linear), pinta cada nó via [`rampColor`](Referência-de-Funções#rampcolor),
atualiza legenda e subtítulo.

## Estatística descritiva

[`renderStatTable(rows)`](Referência-de-Funções#renderstattable) — L1783. Uma linha por métrica
(`n, Soma, Média, Mediana, Mín, Máx, σ, CV`) com uma "swatch" de cor. Precisão decimal adaptativa
por magnitude do máximo (`< 30` → 2 casas, `< 500` → 1, senão 0).

## Correlação

[`renderCorr(rows)`](Referência-de-Funções#rendercorr) — L1806. Matriz simétrica r de Pearson entre
tipos de bebida. Cada célula:
- cor de fundo por [`corrColor`](Referência-de-Funções#corrcolor) (azul negativo ↔ citron positivo);
- texto legível por [`textOn`](Referência-de-Funções#texton);
- significância (`*`/`**`/`***`/`n.s.`) por [`pValue`](Referência-de-Funções#pvalue);
- `title` com r, n e p exatos.

Abaixo, `#etaBox` mostra a legenda de significância e o **η²** do continente sobre a métrica em
foco ([`etaSquared`](Referência-de-Funções#etasquared)).

## Dispersão

[`renderScatter(rows)`](Referência-de-Funções#renderscatter) — L1840. Scatter SVG entre `APP.sx` e
`APP.sy`:
- pontos coloridos por continente (`CONT_COLOR`); clique fixa o país; hover mostra tooltip;
- **reta de regressão** animada (dash "desenhando") quando há r;
- caixa de estatísticas: Pearson r (+ força qualitativa), R², n, p-valor e a equação da reta;
- exige ≥2 pares completos, senão mostra "Sem pares suficientes".

## Ranking

[`renderRank(rows)`](Referência-de-Funções#renderrank) — L1920. Top 15 ou Menores 15
(`APP.rankDir`) na métrica em foco. Barras animadas (largura proporcional ao máximo, cor por
`rampColor`), com `dot` de continente, nome truncado a 22 chars e valor à direita. Clique fixa o país.

## Continentes

[`renderContinents(rows)`](Referência-de-Funções#rendercontinents) — L1974. Barras empilhadas por
continente. Usa as métricas **exceto `total`** (o mix de bebidas), ou todas se só houver `total`.
Dois modos (`APP.contMode`):
- **`abs`** — largura proporcional à soma das médias (escala global pelo maior continente);
- **`pct`** — cada continente normalizado a 100% (composição do mix).

Tooltip por segmento mostra média, share do mix e nº de países. Ordena por total decrescente.

## Tabela

[`renderTable(rows)`](Referência-de-Funções#rendertable) — L2051. Base analítica completa:
- colunas `#, País, Continente` + uma por métrica;
- ordenação por clique no cabeçalho (`APP.sort`); nome/continente por `localeCompare('pt-BR')`,
  métricas numéricas com nulos ao fim;
- busca local (`APP.tq`) por `key()` sobre nome e continente;
- clique na linha fixa/desfixa o país;
- nomes escapados com [`esc()`](Referência-de-Funções#esc) — ver
  [XSS](Segurança-Tratamento-de-Entrada-XSS).

## Formatação numérica

Helpers em L926–L932:

| Helper | Uso |
|---|---|
| `nfInt`/`nf1`/`nf2` | `Intl.NumberFormat('pt-BR')` com 0/1/2 casas. |
| `fmt(v, d)` | Formata com `d` casas; `—` para nulo/não-finito. |
| `fmtAuto(v)` | Casas conforme magnitude (≥1000→0, ≥100→1, senão 2). |

> [!NOTE]
> A precisão decimal dos KPIs, da tabela de estatística e das células é **adaptativa** pelo máximo
> da métrica — evita "0,00" em métricas grandes e "89" onde 1 casa importa. A lógica se repete
> (`d.max < 30 ? 2 : d.max < 500 ? 1 : 0`); um candidato de refatoração está no
> [backlog](Backlog-de-Melhorias).

---

### Veja também
- [Estatística](Estatística)
- [Projeção e mapa](Projeção-e-Mapa)
- [Tokens CSS](Tokens-CSS)
