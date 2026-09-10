[Início](Home) › Módulos › Controles e filtros

# Controles e filtros

> Como os widgets de filtro são construídos a partir do dataset e como cada interação muta `APP` e
> dispara o render. Cobre o segmento de métrica, os chips de continente, a faixa de consumo, a
> busca/fixação de países e os mini-segmentos dos cards.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1456–L1583, L1459–L1492, L2527–L2564 |
| **Páginas relacionadas** | [Estado e render](Estado-e-Render) · [Objeto APP](Objeto-APP) · [Como adicionar um filtro](Guia-Como-Adicionar-Filtro) |

## Os quatro filtros primários

Todos vivem em `APP.f` e são aplicados por [`filtered()`](Referência-de-Funções#filtered):

| Filtro | Estado | Widget | Construtor |
|---|---|---|---|
| Continente | `f.conts` (Set) | chips | [`buildContinentChips`](Referência-de-Funções#buildcontinentchips) |
| Tipo de bebida (métrica em foco) | `APP.metric` | segmento | [`buildMetricSeg`](Referência-de-Funções#buildmetricseg) |
| Faixa de consumo | `f.lo`/`f.hi` | slider duplo | [`resetRange`](Referência-de-Funções#resetrange) / [`paintRange`](Referência-de-Funções#paintrange) |
| Países fixados | `f.countries` (Set de `canonK`) | busca + tags | [`openPicker`](Referência-de-Funções#openpicker) / [`renderCountryTags`](Referência-de-Funções#rendercountrytags) |

## Segmento de métrica

`buildMetricSeg()` (L1497) cria um botão por métrica presente. Ao clicar:
`APP.metric = m; APP.sort.col = m; resetRange(); renderAll()`. Mudar a métrica **reseta a faixa de
consumo** (a escala muda) e reordena a tabela pela nova métrica. `aria-pressed` marca o ativo.

## Chips de continente

`buildContinentChips()` (L1513) lista só os continentes **presentes** no dataset, na ordem de
`CONT_ORDER`. Cada chip tem um `.dot` colorido por `CONT_COLOR`. Clique alterna presença em
`f.conts` (toggle) e chama `renderAll()`. Filtro vazio = todos.

## Faixa de consumo (slider duplo)

Dois `<input type="range">` sobrepostos (`#rMin`/`#rMax`):

- `resetRange()` (L1459) — chamada ao importar e ao trocar de métrica. Define min/max/step a partir
  de `describe(metricValues(metric))`; `step = max((hi-lo)/300, 0.0001)`.
- `paintRange()` (L1469) — pinta a faixa preenchida (`#rFill`), os rótulos `mín/máx` e o selo
  `completa`/`ativa`.
- No boot (L2529–L2537), `onRange` normaliza `lo>hi` (troca), atualiza `APP.f` e chama `renderAll`
  com **debounce de 90 ms** — evita re-render a cada pixel do arraste.

## Busca e fixação de países

- `openPicker(q)` (L1563) — filtra `APP.ds.rows` por `key(q)` batendo em `r.k` ou no continente;
  mostra até 60 resultados com marcador ✓ para os já fixados. Clique alterna em `f.countries`
  (usando `canonK`).
- `renderCountryTags()` (L1548) — desenha as "tags" removíveis dos países fixados e o contador.
- O picker fecha ao clicar fora (L2543–L2545).

> [!TIP]
> Fixar países é aditivo aos outros filtros: um país fixado **também precisa** passar pelo filtro
> de faixa, exceto quando seu valor é nulo — [`filtered()`](Referência-de-Funções#filtered) deixa passar
> nulos somente quando há países fixados (`return countries.size > 0`).

## Mini-segmentos dos cards

Controles locais que **não** mexem em `APP.f`, cada um repintando só o seu painel (L2553–L2562):

| Segmento | Estado | Efeito |
|---|---|---|
| `#mapScale` | `APP.mapScale` | `renderMap(filtered())` — quantis × linear |
| `#rankDir` | `APP.rankDir` | `renderRank(filtered())` — maiores × menores |
| `#contMode` | `APP.contMode` | `renderContinents(filtered())` — absoluto × mix % |
| `#sx`/`#sy` | `APP.sx`/`APP.sy` | `renderScatter(filtered())` — eixos do scatter |

A função utilitária `seg(sel, attr, prop, after)` (L2553) cabeia os três primeiros de forma
genérica lendo `data-*`; os eixos do scatter usam [`buildScatterSegs`](Referência-de-Funções#buildscattersegs)
por serem dinâmicos (dependem das métricas do dataset).

## Limpar filtros

`#clearAll` (L2546) e `#qCountry`/`clearAll` zeram `f.conts` e `f.countries`, resetam a faixa e
re-renderizam. Note que **não** troca a métrica em foco.

```mermaid
flowchart TD
    subgraph Primários["APP.f → filtered() → renderAll()"]
        C[chips continente]
        M[segmento métrica]
        R[faixa consumo]
        P[países fixados]
    end
    subgraph Locais["repintam 1 painel"]
        MS[mapScale]
        RD[rankDir]
        CM[contMode]
        SXY[sx / sy]
    end
    C & M & R & P --> RA[renderAll]
    MS --> RM[renderMap]
    RD --> RK[renderRank]
    CM --> RC[renderContinents]
    SXY --> RS[renderScatter]
```

---

### Veja também
- [Como adicionar um filtro](Guia-Como-Adicionar-Filtro)
- [Objeto APP](Objeto-APP)
- [Render dos painéis](Render-dos-Painéis)
