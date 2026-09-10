[Início](Home) › Arquitetura › Estrutura do index.html

# Estrutura do `index.html`

> Mapa de linhas do arquivo único. Use esta página como índice para pular direto ao trecho certo
> ao editar. Referências válidas para o commit `d1b4f7a` (2640 linhas, ~228 KB).

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) (arquivo inteiro) |
| **Páginas relacionadas** | [Visão arquitetural](Visão-Arquitetural) · [Referência de funções](Referência-de-Funções) · [Tokens CSS](Tokens-CSS) |

## Mapa geral

| Faixa | Bloco |
|---|---|
| L1–L9 | `<head>`: meta, título, preconnect + Google Fonts (Poppins). |
| L10–L567 | `<style>` — tokens + layout. |
| L569–L905 | `<body>` — markup. |
| L907–L910 | `<script id="world-geometry">` — `WORLD_TOPO`. |
| L911–L2638 | `<script>` — núcleo + estado/render/boot. |

## `<style>` (L10–L567)

| Seção CSS | Linha |
|---|---|
| Brand tokens (`:root`) + tema claro | L11–L61 |
| Reset e base (`body`, tipografia, `.num`) | L63–L78 |
| shell (`.wrap`, `header.top`, `.btn`) | L80–L120 |
| dropzone / empty state | L122–L154 |
| filter bar | L155–L245 |
| KPI | L246–L263 |
| cards / grid | L264–L286 |
| map | L287–L326 |
| charts | L327–L405 |
| site footer | L406–L416 |
| floating support button | L417–L427 |
| previsão do tempo (cabeçalho) | L428–L440 |
| FAB "Fale com seus DADOS" | L441–L455 |
| painel de chat | L456–L517 |
| support modal | L518–L566 |

Detalhes em [Tokens CSS](Tokens-CSS) e [Layout e cards](Layout-e-Cards).

## `<body>` markup (L569–L905)

| Elemento | Linha | Nota |
|---|---|---|
| `header.top` (logo SVG, clima, status, tema, export, import) | L571–L627 | Wordmark usa `fill="var(--logo)"`. |
| `#stage` — empty state / dropzone | L631–L656 | Escondido após importar. |
| `#board` — dashboard | L659–L822 | `hidden` até o primeiro `loadText`. |
| `#warn` — banner de avisos | L661 | Preenchido por `ds.warnings`. |
| `.filters` (continente, métrica, faixa, países) | L664–L695 | Ver [Controles](Controles-e-Filtros). |
| `#kpis` | L698 | Preenchido por `renderKPIs`. |
| `.grid` com 7 cards | L700–L811 | mapa `c8`, stats `c4`, corr `c5`, scatter `c7`, rank `c6`, continentes `c6`, tabela full. |
| `.foot` / `#tip` / `#toast` | L813–L826 | Rodapé de metadados, tooltip, toast. |
| `footer.site-footer` (autor, versão) | L828–L834 | Fabio Liger · Versão 1.0. |
| `#btnSupport` + `#supportOverlay` | L836–L870 | FAB e modal de suporte. |
| `#btnChat` + `#chatPanel` | L873–L905 | FAB e painel de chat. |

## `<script id="world-geometry">` (L907–L910)

Uma única atribuição `const WORLD_TOPO = {...}` com o TopoJSON Natural Earth 110m (só geometria de
fronteiras). É a linha mais longa do arquivo. Consumida por
[`buildPaths()`](Referência-de-Funções#buildpaths) via
[`buildMapOnce()`](Referência-de-Funções#buildmaponce).

## `<script>` principal (L911–L2638)

### Núcleo (L911–L1335)

| Sub-bloco | Linha |
|---|---|
| helpers (`$`, `$$`, `el`, formatadores) | L919–L932 |
| [`key()`](Referência-de-Funções#key) | L935–L946 |
| paleta (`BRAND`, `RAMP`, `CONT_COLOR`) | L948–L960 |
| métricas (`METRIC_DEF`, `METRIC_SEQ`) | L962–L969 |
| [`GEO_REF`](Referência-Geográfica-e-Chaves) + aliases | L971–L1041 |
| `TOPO_ALIAS`, `geoLookup` | L1043–L1052 |
| [`equalEarth`](Referência-de-Funções#equalearth) | L1054–L1063 |
| `decodeArcs`, `ringOf`, [`buildPaths`](Referência-de-Funções#buildpaths) | L1065–L1124 |
| `sniffDelim`, `parseCSV`, `num` | L1126–L1166 |
| `HEAD_RULES`, [`buildDataset`](Referência-de-Funções#builddataset), `normalizeContinent` | L1168–L1249 |
| estatística (`describe`, `pearson`, `pValue`, `etaSquared`) | L1251–L1310 |
| escalas de cor (`rampColor`, `textOn`, `corrColor`) | L1312–L1334 |

### Estado, render e interação (L1336–L2636)

| Sub-bloco | Banner / linha |
|---|---|
| `APP` + helpers de UI (toast, tooltip, reveal, countUp) | L1340–L1407 |
| `DADOS` (loadText, readFile, filtros) | L1409–L1492 |
| `CONTROLES` (segmentos, chips, picker) | L1494–L1583 |
| `RENDER` (renderAll + 8 renderizadores + exportCSV) | L1585–L2122 |
| `CHAVES (.env)` (objeto `ENV`) | L2124–L2160 |
| `PREVISÃO DO TEMPO` | L2162–L2233 |
| `CHAT COM OS DADOS (Gemini)` | L2235–L2493 |
| `BOOT` (IIFE) | L2495–L2636 |

> [!TIP]
> Ao editar, confira o número de linha com uma busca pelo nome da função — o arquivo cresce e as
> linhas deslocam. Esta documentação é regenerada semanalmente; se os números divergirem, é sinal
> de que o código mudou desde a última execução do agente de documentação.

---

### Veja também
- [Visão arquitetural](Visão-Arquitetural)
- [Referência de funções](Referência-de-Funções)
- [Boot](Boot)
