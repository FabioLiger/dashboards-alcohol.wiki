[Início](Home) › Arquitetura › Visão arquitetural

# Visão arquitetural

> O `index.html` é montado em quatro blocos na ordem: estilo, markup, geometria do mundo e
> script. O script se divide em um **núcleo puro** (parsing, geo, projeção, estatística) e uma
> **camada de estado/render/interação** sobre o objeto único `APP`.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) — blocos em L10, L569, L907, L911 |
| **Páginas relacionadas** | [Estrutura do index.html](Estrutura-do-index-html) · [Fluxo de dados](Fluxo-de-Dados) · [Estado e render](Estado-e-Render) |

## Sumário

- [Os quatro blocos](#os-quatro-blocos)
- [Núcleo × camada de estado](#núcleo--camada-de-estado)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Princípios de design](#princípios-de-design)

## Os quatro blocos

O arquivo, na ordem física, tem quatro grandes blocos delimitados por banners de comentário:

| # | Bloco | Linhas | Conteúdo |
|---|---|---|---|
| 1 | `<style>` | L10–L567 | Tokens de marca (custom properties) + todo o layout. |
| 2 | markup `<body>` | L569–L905 | Cabeçalho, empty state/dropzone, filtros, KPIs, 7 cards, rodapé, tooltip, toast, FABs, modais. |
| 3 | `<script id="world-geometry">` | L907–L910 | `WORLD_TOPO` — TopoJSON Natural Earth 110m, **só geometria**. |
| 4 | `<script>` | L911–L2638 | Núcleo + camada de estado/render/boot. |

Detalhamento linha-a-linha em [Estrutura do index.html](Estrutura-do-index-html).

## Núcleo × camada de estado

O quarto bloco tem duas metades, cada uma com seu banner:

### Núcleo (L911–L1335) — "parsing, reconciliação geográfica, projeção e estatística"

Funções **puras e sem efeito colateral de DOM**, testáveis isoladamente. É onde vivem
[`key()`](Referência-de-Funções#key), [`GEO_REF`](Referência-Geográfica-e-Chaves),
[`buildDataset()`](Referência-de-Funções#builddataset),
[`equalEarth()`](Referência-de-Funções#equalearth),
[`buildPaths()`](Referência-de-Funções#buildpaths) e a
[estatística](Estatística). Não conhecem o `APP`.

### Camada de estado, render e interação (L1336–L2636)

Organizada por banners:

| Banner | Linhas | Papel | Página |
|---|---|---|---|
| `DADOS` | L1409 | Carregamento de arquivo e filtros. | [Parsing de CSV](Parsing-de-CSV) |
| `CONTROLES` | L1494 | Construção dos widgets de filtro. | [Controles e filtros](Controles-e-Filtros) |
| `RENDER` | L1585 | `renderAll()` + os 8 renderizadores. | [Render dos painéis](Render-dos-Painéis) |
| `CHAVES (.env)` | L2124 | Objeto `ENV`. | [Chaves (.env)](Chaves-ENV) |
| `PREVISÃO DO TEMPO` | L2162 | OpenWeatherMap. | [Previsão do tempo](Previsão-do-Tempo) |
| `CHAT COM OS DADOS (Gemini)` | L2235 | Contexto, chamada REST, UI do chat. | [Chat Gemini](Chat-com-os-Dados-Gemini) |
| `BOOT` | L2495 | IIFE de inicialização e cabeamento de eventos. | [Boot](Boot) |

## Diagrama de componentes

```mermaid
flowchart TB
    subgraph B2["Bloco 2 · Markup (DOM)"]
        DOM[header · dropzone · filtros · KPIs · 7 cards · FABs · modais]
    end
    subgraph B3["Bloco 3 · Geometria"]
        TOPO[(WORLD_TOPO · TopoJSON)]
    end
    subgraph B4a["Bloco 4a · Núcleo (puro)"]
        KEY[key / GEO_REF / TOPO_ALIAS]
        CSV[parseCSV / num / buildDataset]
        PROJ[equalEarth / decodeArcs / buildPaths]
        STAT[describe / pearson / pValue / etaSquared]
    end
    subgraph B4b["Bloco 4b · Estado & Render"]
        APP[(APP)]
        RENDER[renderAll + 8 renderizadores]
        CTRL[controles e filtros]
        ENVc[ENV .env]
        INT[Gemini · OpenWeather · Supabase]
    end

    DOM -->|eventos| CTRL --> APP
    CSV --> APP
    KEY --> CSV
    TOPO --> PROJ --> RENDER
    APP --> RENDER --> DOM
    STAT --> RENDER
    APP -.contexto.-> INT
    ENVc --> INT
```

## Princípios de design

1. **Estado único, render total.** Uma interação muda `APP` e chama
   [`renderAll()`](Referência-de-Funções#renderall); não há render incremental. Ver
   [Estado e render](Estado-e-Render).
2. **Núcleo puro isolado do DOM.** Facilita raciocínio e evita efeitos colaterais escondidos.
3. **`key()` é a única ponte de nomes** entre CSV, geografia e mapa. Ver
   [Conciliação de países](Conciliação-de-Países).
4. **Degradação silenciosa.** Falta de chave, geolocalização negada ou erro de rede nunca viram
   erro visível — a funcionalidade apenas não aparece. Ver [Troubleshooting](Troubleshooting).
5. **Dados do usuário nunca saem sem ação explícita.** O núcleo é offline; só chat e suporte
   enviam algo, e por ação do usuário. Ver [Segurança](Segurança-Chaves-de-API).

---

### Veja também
- [Estrutura do index.html](Estrutura-do-index-html)
- [Fluxo de dados](Fluxo-de-Dados)
- [Estado e render](Estado-e-Render)
