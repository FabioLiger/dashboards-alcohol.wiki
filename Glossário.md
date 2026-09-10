[Início](Home) › Visão geral › Glossário

# Glossário

> Termos de negócio, estatística, geografia e código usados no painel e nesta documentação.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) |
| **Páginas relacionadas** | [Produto](Produto) · [Estatística](Estatística) · [Referência de funções](Referência-de-Funções) |

## Negócio e domínio

| Termo | Definição |
|---|---|
| **Porção (serving)** | Unidade de consumo per capita/ano para cerveja, destilados e vinho (população 15+). Rodapé em `index.html` L816. |
| **Álcool puro total** | Litros de álcool puro por pessoa/ano — a métrica `total`. Unidade `litros/ano`. |
| **Métrica em foco** | A métrica selecionada no segmento *Tipo de bebida* (`APP.metric`). Define mapa, KPIs, ranking, faixa e η². Ver [objeto APP](Objeto-APP). |
| **Seleção / recorte** | O subconjunto de países que resta após aplicar os filtros ativos — resultado de [`filtered()`](Referência-de-Funções#filtered). |
| **País fixado** | País adicionado manualmente ao filtro (`APP.f.countries`), por clique no mapa/scatter/ranking/tabela ou pela busca. |

## Estatística

| Termo | Definição |
|---|---|
| **Média / Mediana** | Média aritmética e 50º percentil (interpolado). [`describe()`](Referência-de-Funções#describe). |
| **σ (desvio-padrão)** | Desvio-padrão **amostral** (denominador n−1). |
| **CV** | Coeficiente de variação = σ/média (adimensional; exibido em %). |
| **Q1 / Q3** | 1º e 3º quartis por interpolação linear. |
| **Pearson r** | Coeficiente de correlação linear entre duas métricas. [`pearson()`](Referência-de-Funções#pearson). |
| **R²** | Quadrado de r — fração da variação explicada pela regressão linear. |
| **p-valor** | Probabilidade bicaudal aproximada via **transformação z de Fisher** + cauda normal (Abramowitz & Stegun 26.2.17). [`pValue()`](Referência-de-Funções#pvalue). |
| **η² (eta ao quadrado)** | Fração da variância do consumo explicada pelo agrupamento por continente — o substituto honesto para "correlação com o país" (categórico). [`etaSquared()`](Referência-de-Funções#etasquared). |
| **n.s. / \* / \*\* / \*\*\*** | Significância: não significativo, p<0,05, p<0,01, p<0,001. |

## Geografia e mapa

| Termo | Definição |
|---|---|
| **Chave canônica (`key`)** | Nome de país normalizado (sem acento/pontuação, minúsculo) — a única chave de junção entre CSV, `GEO_REF` e mapa. [`key()`](Referência-de-Funções#key). |
| **`GEO_REF`** | `Map` de `key(nome) → {continent, name}` sobre ~200 países + aliases PT/EN. Ver [Geo-ref e chaves](Referência-Geográfica-e-Chaves). |
| **`TOPO_ALIAS`** | Mapa dos nomes da malha Natural Earth para o nome canônico. |
| **Equal Earth** | Projeção cartográfica equivalente (preserva área), em forma fechada. [`equalEarth()`](Referência-de-Funções#equalearth). |
| **TopoJSON** | Formato de geometria com arcos delta compartilhados; decodificado à mão. [`decodeArcs()`](Referência-de-Funções#decodearcs). |
| **Antimeridiano** | Longitude ±180°; o subpath é cortado ali para evitar faixas horizontais. Ver [Projeção e mapa](Projeção-e-Mapa). |
| **Coroplético** | Mapa temático que colore regiões por valor de uma variável. |
| **Quebras por quantis** | Classes de cor com igual número de países (padrão do mapa). [`quantileBreaks()`](Referência-de-Funções#quantilebreaks). |

## Código e infraestrutura

| Termo | Definição |
|---|---|
| **`APP`** | Objeto único de estado global. [Objeto APP](Objeto-APP). |
| **`renderAll()`** | Refiltra e repinta todos os painéis. Não há render incremental. [Estado e render](Estado-e-Render). |
| **`ENV`** | Parser de `.env` com fallback em `localStorage`. [Chaves (.env)](Chaves-ENV). |
| **Cadeia de fallback** | Lista de modelos Gemini tentados em ordem até um responder. [Chat Gemini](Chat-com-os-Dados-Gemini). |
| **`file://` × HTTP** | Sob `file://` o `fetch()` é bloqueado; sob HTTP o `.env` e o auto-load funcionam. [Como rodar](Como-Rodar). |
| **Publishable key** | Chave publicável do Supabase, segura no cliente (RLS só permite INSERT). [Supabase](Integração-Supabase-Suporte). |

---

### Veja também
- [Produto](Produto)
- [Estatística](Estatística)
- [Conciliação de países](Conciliação-de-Países)
