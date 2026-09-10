[Início](Home) › Referência › Objeto APP

# Objeto `APP`

> Todos os campos do objeto único de estado, seus valores possíveis, quem os altera e o que
> disparam. Referência para quem vai adicionar filtros ou painéis.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1340–L1355 |
| **Páginas relacionadas** | [Estado e render](Estado-e-Render) · [Controles e filtros](Controles-e-Filtros) · [Referência de funções](Referência-de-Funções) |

## Campos

| Campo | Tipo | Default | Quem altera | Efeito |
|---|---|---|---|---|
| `ds` | objeto\|null | `null` | [`loadText`](Referência-de-Funções#loadtext) | Dataset importado; `null` = tela vazia. |
| `metric` | string | `'total'` | [`buildMetricSeg`](Referência-de-Funções#buildmetricseg) | Métrica em foco (mapa, KPIs, ranking, faixa, η²). |
| `f.conts` | Set\<string> | vazio | chips de continente | Filtro de continentes (vazio = todos). |
| `f.countries` | Set\<string> | vazio | mapa/scatter/ranking/tabela/picker | Países fixados (por `canonK`). |
| `f.lo` / `f.hi` | number\|null | `null` | [`resetRange`](Referência-de-Funções#resetrange)/slider | Faixa de consumo na métrica em foco. |
| `mapScale` | `'quantile'`\|`'linear'` | `'quantile'` | `#mapScale` | Escala de cor do mapa. |
| `rankDir` | `'desc'`\|`'asc'` | `'desc'` | `#rankDir` | Maiores × Menores no ranking. |
| `contMode` | `'abs'`\|`'pct'` | `'abs'` | `#contMode` | Média absoluta × mix % nos continentes. |
| `sx` / `sy` | string | `'beer'`/`'total'` | `#sx`/`#sy` | Eixos X/Y do scatter. |
| `sort.col` | string\|null | `null` | cabeçalho da tabela | Coluna de ordenação da tabela. |
| `sort.dir` | `'asc'`\|`'desc'` | `'desc'` | cabeçalho da tabela | Direção da ordenação. |
| `tq` | string | `''` | `#qTable` | Busca textual na tabela. |
| `view.k` | number | `1` | zoom do mapa | Fator de zoom (1–9). |
| `view.x` / `view.y` | number | `0` | pan do mapa | Deslocamento do mapa. |

## Semeadura no import

[`loadText`](Referência-de-Funções#loadtext) (L1417–L1423) redefine ao importar:
- `metric` = `'total'` se existir, senão a 1ª métrica;
- `sx` = 1ª métrica; `sy` = `'total'` (ou 2ª, ou 1ª);
- limpa `f.conts`/`f.countries`; `sort = {col: metric, dir:'desc'}`; `tq = ''`.

## Estado fora de `APP`

| Variável | Linha | Papel |
|---|---|---|
| `MAP_PATHS` / `MAP_NODES` | L1354–L1355 | Cache de geometria do mapa. |
| `TIP` | L1370 | Referência ao tooltip. |
| `WEATHER` | L2193 | Dados do clima. |
| `CHAT` | L2239 | Estado do chat (`open`, `busy`, `hist`, `model`). |
| `ENV.vals` | L2131 | Chaves lidas do `.env`. |

## Invariante de mutação

> [!IMPORTANT]
> **Todo caminho que muda `APP` termina em [`renderAll()`](Referência-de-Funções#renderall)** (ou num
> renderizador específico, para mini-segmentos). Não altere `APP` sem re-renderizar, nem
> re-renderize sem antes atualizar `APP` — é o que mantém os oito painéis coerentes. Ver
> [Estado e render](Estado-e-Render).

---

### Veja também
- [Estado e render](Estado-e-Render)
- [Controles e filtros](Controles-e-Filtros)
- [Como adicionar um filtro](Guia-Como-Adicionar-Filtro)
