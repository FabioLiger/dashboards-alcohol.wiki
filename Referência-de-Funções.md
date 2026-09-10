[Início](Home) › Referência › Funções

# Referência de funções

> Catálogo de todas as funções do `index.html`: assinatura, parâmetros, retorno, efeitos e onde é
> chamada. Agrupado por área. Âncoras estáveis para links de outras páginas.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L919–L2636 |
| **Páginas relacionadas** | [Objeto APP](Objeto-APP) · [Estrutura do index.html](Estrutura-do-index-html) · [Render dos painéis](Render-dos-Painéis) |

## Índice

- **Helpers:** [`$` `$$` `el`](#helpers) · [`esc`](#esc) · [`fmt` / `fmtAuto`](#fmt)
- **Núcleo geo/CSV:** [`key`](#key) · [`equalEarth`](#equalearth) · [`decodeArcs`](#decodearcs) · [`ringOf`](#ringof) · [`buildPaths`](#buildpaths) · [`sniffDelim`](#sniffdelim) · [`parseCSV`](#parsecsv) · [`num`](#num) · [`buildDataset`](#builddataset) · [`normalizeContinent`](#normalizecontinent) · [`geoLookup`](#geolookup)
- **Estatística:** [`describe`](#describe) · [`pearson`](#pearson) · [`pValue`](#pvalue) · [`etaSquared`](#etasquared)
- **Cor:** [`rampColor`](#rampcolor) · [`textOn`](#texton) · [`corrColor`](#corrcolor) · [`quantileBreaks`](#quantilebreaks)
- **UI base:** [`toast`](#toast) · [`setStatus`](#setstatus) · [`tipShow` / `tipMove` / `tipHide`](#tipshow) · [`armReveal`](#armreveal) · [`countUp`](#countup)
- **Dados/filtros:** [`loadText`](#loadtext) · [`readFile`](#readfile) · [`metricValues`](#metricvalues) · [`resetRange`](#resetrange) · [`paintRange`](#paintrange) · [`filtered`](#filtered)
- **Controles:** [`buildMetricSeg`](#buildmetricseg) · [`buildContinentChips`](#buildcontinentchips) · [`buildScatterSegs`](#buildscattersegs) · [`renderCountryTags`](#rendercountrytags) · [`openPicker`](#openpicker)
- **Render:** [`renderAll`](#renderall) · [`renderKPIs`](#renderkpis) · [`buildMapOnce`](#buildmaponce) · [`renderMap`](#rendermap) · [`wireMapInteractions`](#wiremapinteractions) · [`clickCountry`](#clickcountry) · [`rowByKey`](#rowbykey) · [`countryTip`](#countrytip) · [`renderStatTable`](#renderstattable) · [`renderCorr`](#rendercorr) · [`renderScatter`](#renderscatter) · [`renderRank`](#renderrank) · [`renderContinents`](#rendercontinents) · [`renderTable`](#rendertable) · [`exportCSV`](#exportcsv)
- **Integrações:** [`ENV.*`](#env) · [`fetchWeather`](#fetchweather) · [`renderWeather`](#renderweather) · [`initWeather`](#initweather) · [`wxSvg` / `wxGroup`](#wxsvg) · [`geminiModels`](#geminimodels) · [`filterSummary`](#filtersummary) · [`chatContext`](#chatcontext) · [`geminiAsk`](#geminiask) · [`chatPush`](#chatpush) · [`chatSyncCtx`](#chatsyncctx) · [`chatSuggestions`](#chatsuggestions) · [`chatSubmit`](#chatsubmit) · [`chatReset`](#chatreset) · [`chatToggle`](#chattoggle)

---

## Helpers

### esc
`esc(s) → string` · L2379. Escapa `&`, `<`, `>` para inserção segura via `innerHTML`.
**Chamada em:** `buildDataset`, `renderTable`, `chatPush`, `openPicker`, `renderCountryTags`,
`loadText`. Ver [XSS](Segurança-Tratamento-de-Entrada-XSS).

### fmt
`fmt(v, d)` / `fmtAuto(v)` · L929–L932. Formatação pt-BR. `fmt` usa `d` casas (0/1/2); `fmtAuto`
escolhe casas pela magnitude. `—` para nulo/não-finito. `$`, `$$`, `el` (L920–L924) são atalhos de
`querySelector`, `querySelectorAll` e criação de elemento SVG.

---

## Núcleo geo/CSV

### key
`key(s) → string` · L935. Canonicaliza nome de país (NFD sem diacríticos, minúsculo, normalizações
semânticas, colapso alfanumérico). **A única chave de junção do projeto.**
**Chamada em:** `GEO_REF`, `geoLookup`, `buildDataset`, `openPicker`, `renderTable`, `buildPaths`.
Detalhes em [Geo-ref e chaves](Referência-Geográfica-e-Chaves#keys--o-canonicalizador).

### equalEarth
`equalEarth(lon, lat) → [x, y]` · L1056. Projeção Equal Earth em forma fechada. Coordenadas do
plano da projeção (não pixels). **Chamada em:** `buildPaths`. Ver
[Projeção e mapa](Projeção-e-Mapa#equalearth).

### decodeArcs
`decodeArcs(topo) → arcos[]` · L1066. Desfaz deltas do TopoJSON e aplica `scale`/`translate`.
**Chamada em:** `buildPaths`.

### ringOf
`ringOf(arcs, idx) → pontos[]` · L1073. Monta um anel a partir de índices de arco; índice negativo
= arco invertido (`~i`). **Chamada em:** `buildPaths`.

### buildPaths
`buildPaths(topo, W, H, pad) → [{topoName, canon, k, d}]` · L1082. Projeta as geometrias, corta no
antimeridiano, arredonda, monta o `d` de cada país. Pula Antártida. **Chamada em:** `buildMapOnce`.
Ver [corte no antimeridiano](Projeção-e-Mapa#corte-no-antimeridiano).

### sniffDelim
`sniffDelim(text) → char` · L1127. Detecta separador (`, ; \t |`) pela 1ª linha. **Chamada em:** `parseCSV`.

### parseCSV
`parseCSV(text) → linhas[][]` · L1137. Máquina de estados com aspas e `""`; remove BOM; ignora `\r`;
descarta linhas vazias. **Chamada em:** `buildDataset`.

### num
`num(v) → number|null` · L1156. Número tolerante a formatos PT/EN, `%`, espaços e sentinelas de
vazio. **Chamada em:** `buildDataset` (`isNumCol` e leitura de valores). Ver
[casos de `num`](Parsing-de-CSV#num--número-tolerante).

### buildDataset
`buildDataset(text, fileName) → {rows, metrics, warnings, cols, head, fileName, unmapped}` · L1178.
Orquestra o parsing: cabeçalho via `HEAD_RULES` + heurística, deduplicação, resolução de continente,
leitura de métricas. Lança `Error` em falhas fatais. **Chamada em:** `loadText`.

### normalizeContinent
`normalizeContinent(s) → string` · L1238. Mapeia rótulos PT/EN de continente para a forma canônica;
`''` se não reconhecer. **Chamada em:** `buildDataset`.

### geoLookup
`geoLookup(name) → {continent, name}|null` · L1052. `GEO_REF.get(key(name)) || null`.
**Chamada em:** `buildDataset`.

---

## Estatística

Ver [Estatística](Estatística) para as fórmulas.

### describe
`describe(arr) → {n, sum, mean, median, min, max, sd, cv, q1, q3}` · L1253. Descritivas sobre
valores limpos e ordenados; σ amostral (n−1). **Chamada em:** `renderKPIs`, `renderStatTable`,
`renderContinents`, `renderMap`, `resetRange`, `chatContext`, `filterSummary`.

### pearson
`pearson(xs, ys) → {r, n, slope?, intercept?, mx?, my?}` · L1264. Pearson sobre pares completos
(n≥3). **Chamada em:** `renderCorr`, `renderScatter`, `chatContext`.

### pValue
`pValue(r, n) → number|null` · L1280. p-valor bicaudal via z de Fisher + cauda normal (A&S 26.2.17).
**Chamada em:** `renderCorr`, `renderScatter`.

### etaSquared
`etaSquared(rows, metric) → {eta2, k, n}|null` · L1291. Fração da variância explicada pelo
continente. **Chamada em:** `renderCorr`.

---

## Cor

### rampColor
`rampColor(t) → hex` · L1315. Interpola a rampa `RAMP` (azul→citron) em `t∈[0,1]`. **Chamada em:**
`renderMap`, `renderRank`.

### textOn
`textOn(hex) → '#12210A'|'#FFFFFF'` · L1322. Texto legível por luminância relativa (limiar 0,38).
**Chamada em:** `renderCorr`. Ver [Acessibilidade](Acessibilidade-e-Contraste).

### corrColor
`corrColor(r) → cor` · L1328. Divergente: azul (−) ↔ azul-profundo (0) ↔ citron (+). **Chamada em:** `renderCorr`.

### quantileBreaks
`quantileBreaks(vals, n) → breaks[]` · L1656. `n−1` quebras por quantis (interpolação). **Chamada em:** `renderMap`.

---

## UI base

### toast
`toast(msg, isErr) → void` · L1359. Mostra `#toast` (HTML já escapado pelo chamador). Auto-some em
3,6 s (7 s se erro). **Chamada em:** `loadText`, `exportCSV`, `chatSubmit`, boot (drop/suporte).

### setStatus
`setStatus(txt)` · L1367. Atualiza a pílula `#status`. **Chamada em:** `loadText`.

### tipShow
`tipShow(html, ev)` / `tipMove(ev)` / `tipHide()` · L1371–L1385. Tooltip flutuante `#tip` com
reposicionamento nas bordas. **Chamada em:** mapa, scatter, ranking, continentes.

### armReveal
`armReveal()` · L1391. Arma o `IntersectionObserver` que anima `.reveal` ao entrar na viewport.
**Chamada em:** `loadText`.

### countUp
`countUp(node, to, dec)` · L1396. Anima o número do KPI (respeita `prefers-reduced-motion`).
**Chamada em:** `renderKPIs`.

---

## Dados e filtros

### loadText
`loadText(text, fileName)` · L1412. Constrói o dataset, semeia `APP`, mostra o board, exibe avisos,
constrói widgets e chama `renderAll`. Erro fatal → toast. **Chamada em:** `readFile`, auto-load do boot.

### readFile
`readFile(file)` · L1444. `FileReader.readAsText(file, 'utf-8')` → `loadText`. **Chamada em:** boot
(import, drop).

### metricValues
`metricValues(metric, rows) → (number|null)[]` · L1457. Extrai a coluna de uma métrica. **Chamada em:**
render de KPIs, stat table, correlação, mapa, `resetRange`.

### resetRange
`resetRange()` · L1459. Recalibra o slider de faixa pela métrica atual. **Chamada em:** `loadText`,
`buildMetricSeg`, `#clearAll`.

### paintRange
`paintRange()` · L1469. Pinta a faixa preenchida e os rótulos; selo `completa`/`ativa`. **Chamada em:**
`resetRange`, `renderAll`, `onRange` (boot).

### filtered
`filtered() → rows[]` · L1482. Aplica continentes → países fixados → faixa na métrica em foco.
Nulos passam só se há países fixados. **Chamada em:** `renderAll`, mini-segmentos, `chatContext`,
`exportCSV`. Ver [Fluxo de dados](Fluxo-de-Dados).

---

## Controles

### buildMetricSeg
`buildMetricSeg()` · L1497. Botões de métrica; clique troca `APP.metric`, reseta faixa, re-renderiza.

### buildContinentChips
`buildContinentChips()` · L1513. Chips dos continentes presentes; toggle em `APP.f.conts`.

### buildScatterSegs
`buildScatterSegs()` · L1531. Segmentos `#sx`/`#sy` dos eixos do scatter.

### renderCountryTags
`renderCountryTags()` · L1548. Tags removíveis dos países fixados + contador. **Chamada em:** `renderAll`.

### openPicker
`openPicker(q)` · L1563. Lista até 60 países filtrando por `key(q)`; toggle em `APP.f.countries`.
**Chamada em:** boc (busca).

---

## Render

`renderAll()` (L1588) chama, na ordem: `renderCountryTags`, `paintRange`, `renderKPIs`, `renderMap`,
`renderStatTable`, `renderCorr`, `renderScatter`, `renderRank`, `renderContinents`, `renderTable`,
`chatSyncCtx`. Todas detalhadas em [Render dos painéis](Render-dos-Painéis).

### renderAll
`renderAll()` · L1588. Orquestrador. **Chamada em:** toda mutação de `APP`.

### renderKPIs
`renderKPIs(rows)` · L1604. 7 tiles descritivos com `countUp`.

### buildMapOnce
`buildMapOnce()` · L1640. Constrói paths do mapa uma vez (`MAP_PATHS`/`MAP_NODES`).

### renderMap
`renderMap(rows)` · L1666. Repinta os nós; quebras por quantis/linear; legenda e subtítulo.

### wireMapInteractions
`wireMapInteractions(svg, g)` · L1703. Zoom/pan/clique/tooltip e botões. **Chamada em:** `buildMapOnce`.

### clickCountry
`clickCountry(ev)` · L1760. Fixa/desfixa o país clicado no mapa.

### rowByKey
`rowByKey(k) → row|null` · L1768. Busca linha por `canonK`.

### countryTip
`countryTip(r, fallbackName) → html` · L1770. HTML do tooltip de país (todas as métricas, métrica em
foco destacada).

### renderStatTable
`renderStatTable(rows)` · L1783. Tabela descritiva por métrica.

### renderCorr
`renderCorr(rows)` · L1806. Matriz de Pearson + significância + η².

### renderScatter
`renderScatter(rows)` · L1840. Dispersão + reta + caixa de estatísticas.

### renderRank
`renderRank(rows)` · L1920. Top/Menores 15 em barras.

### renderContinents
`renderContinents(rows)` · L1974. Barras por continente (absoluto/mix %).

### renderTable
`renderTable(rows)` · L2051. Base analítica ordenável/filtrável.

### exportCSV
`exportCSV()` · L2109. Exporta o recorte (`filtered()`) como CSV com BOM. **Chamada em:** `#btnExport`.

---

## Integrações

### ENV
`ENV.get/set/parse/load` · L2130. Leitura de `.env` + fallback `localStorage`. Ver
[Chaves (.env)](Chaves-ENV).

### fetchWeather
`fetchWeather(lat, lon)` async · L2195. Consulta OpenWeatherMap e chama `renderWeather`.

### renderWeather
`renderWeather()` · L2214. Preenche a pílula de clima.

### initWeather
`initWeather()` · L2226. Geolocaliza (se há chave) e dispara `fetchWeather`. **Chamada em:** boot.

### wxSvg
`wxSvg(group)` / `wxGroup(id)` · L2172/L2184. Ícone SVG por grupo e mapeamento código→grupo.

### geminiModels
`geminiModels() → string[]` · L2241. Lê `GEMINI_MODELS` ou usa o default.

### filterSummary
`filterSummary() → string` · L2248. Resumo textual dos filtros ativos (para o prompt).

### chatContext
`chatContext() → string` · L2265. Contexto completo a partir de `filtered()` (corte 90+90 acima de 180).

### geminiAsk
`geminiAsk(question) → {text, model}` async · L2329. Percorre a cadeia de modelos; 401/403 aborta.

### chatPush
`chatPush(kind, text, tag) → node` · L2381. Insere balão (escapado).

### chatSyncCtx
`chatSyncCtx()` · L2402. Atualiza a linha de contexto do chat. **Chamada em:** `renderAll`, `chatToggle`.

### chatSuggestions
`chatSuggestions()` · L2413. 4 perguntas prontas.

### chatSubmit
`chatSubmit()` async · L2431. Fluxo de envio; trata `BAD_KEY`/`NO_KEY`/erro geral.

### chatReset
`chatReset()` · L2477. Limpa histórico e re-semeia.

### chatToggle
`chatToggle(open)` · L2484. Abre/fecha o painel de chat.

---

### Veja também
- [Objeto APP](Objeto-APP)
- [Render dos painéis](Render-dos-Painéis)
- [Estrutura do index.html](Estrutura-do-index-html)
