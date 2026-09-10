[Início](Home) › Arquitetura › Fluxo de dados

# Fluxo de dados

> Do arquivo solto na tela ao pixel colorido no mapa: como o texto do CSV vira `dataset`, entra
> no `APP`, é refiltrado por `filtered()` e repintado pelos oito renderizadores.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1412–L1601, L2632–L2635 |
| **Páginas relacionadas** | [Estado e render](Estado-e-Render) · [Parsing de CSV](Parsing-de-CSV) · [Conciliação de países](Conciliação-de-Países) |

## Sumário

- [Entrada: três caminhos](#entrada-três-caminhos)
- [Da string ao dataset](#da-string-ao-dataset)
- [Do dataset ao APP](#do-dataset-ao-app)
- [O ciclo de render](#o-ciclo-de-render)
- [Diagrama de sequência completo](#diagrama-de-sequência-completo)

## Entrada: três caminhos

O texto do arquivo chega a [`loadText(text, fileName)`](Referência-de-Funções#loadtext) por três vias:

| Caminho | Gatilho | Código |
|---|---|---|
| **Botão** *Importar planilha* | `#btnImport`/`#btnImport2` → `#file.click()` | `index.html` L2510–L2513 |
| **Drag & drop** | soltar arquivo em qualquer ponto da página | L2521–L2525 → [`readFile()`](Referência-de-Funções#readfile) |
| **Auto-load** (só HTTP) | `fetch('../Dados/drinks.csv')` no boot | L2632–L2635 |

`readFile()` usa `FileReader.readAsText(file, 'utf-8')` e, no `onload`, chama `loadText()`.

> [!NOTE]
> O auto-load **falha em silêncio sob `file://`** (o `fetch` é bloqueado pelo navegador). É por
> design — ver [Como rodar](Como-Rodar). Só carrega se o painel for servido por HTTP
> a partir da raiz do projeto, ao lado da pasta `Dados/`.

## Da string ao dataset

[`buildDataset(text, fileName)`](Referência-de-Funções#builddataset) (`index.html` L1178) é o coração do parsing:

```mermaid
flowchart LR
    T[texto bruto] --> P[parseCSV] --> RAW[matriz de linhas]
    RAW --> H[cabeçalho normalizado NFD]
    H --> HR{HEAD_RULES casa?}
    HR -->|sim| COLS[mapa de colunas]
    HR -->|não| HEUR[heurística de coluna numérica + aviso]
    HEUR --> COLS
    COLS --> ROWS[linhas: name, k, canonK, continent, values]
    ROWS --> DS[(dataset)]
```

Cada linha vira `{ name, k, canonK, continent, values }`, onde:
- `k` = [`key(name)`](Referência-de-Funções#key) — chave canônica para deduplicação;
- `canonK` = chave do nome canônico do país (via [`geoLookup`](Referência-Geográfica-e-Chaves)) ou `k` se não casar;
- `values` = `{ beer, spirit, wine, total }` parseados por [`num()`](Referência-de-Funções#num).

Regras de cabeçalho e fallback: ver [Regras de cabeçalho](Regras-de-Cabeçalho).
Países sem correspondência geográfica **permanecem nas estatísticas** e só somem do mapa.

## Do dataset ao APP

[`loadText()`](Referência-de-Funções#loadtext) (L1412) grava o dataset e semeia o estado inicial:

- `APP.ds = ds`;
- `APP.metric` = `'total'` se existir, senão a primeira métrica;
- `APP.sx`/`APP.sy` = eixos default do scatter;
- limpa filtros de continente e países;
- mostra o board, habilita *Exportar*, exibe avisos (`ds.warnings`), constrói os widgets
  ([`buildMetricSeg`](Referência-de-Funções#buildmetricseg),
  [`buildContinentChips`](Referência-de-Funções#buildcontinentchips),
  [`resetRange`](Referência-de-Funções#resetrange),
  [`buildScatterSegs`](Referência-de-Funções#buildscattersegs)) e chama `renderAll()`.

## O ciclo de render

Toda interação subsequente segue o mesmo padrão: **muda `APP` → chama `renderAll()`**.
[`renderAll()`](Referência-de-Funções#renderall) (L1588):

1. `const rows = filtered()` — aplica os filtros ativos uma vez;
2. repinta os oito painéis + tags de país + faixa;
3. `chatSyncCtx()` atualiza a linha de contexto do chat.

[`filtered()`](Referência-de-Funções#filtered) (L1482) aplica, na ordem: continentes → países fixados →
faixa de consumo na métrica em foco. Detalhe importante: valores nulos passam pelo filtro **apenas
quando há países fixados** (`return countries.size > 0`), o que preserva países sem dado quando o
usuário os fixa explicitamente.

## Diagrama de sequência completo

```mermaid
sequenceDiagram
    actor U as Usuário
    participant DOM
    participant readFile
    participant buildDataset
    participant APP
    participant renderAll
    participant filtered

    U->>DOM: solta CSV / clica Importar
    DOM->>readFile: File
    readFile->>buildDataset: texto (utf-8)
    buildDataset->>buildDataset: parseCSV · HEAD_RULES · key · num
    buildDataset-->>APP: APP.ds = dataset
    APP->>renderAll: loadText()
    renderAll->>filtered: aplica filtros
    filtered-->>renderAll: rows (recorte)
    renderAll->>DOM: KPIs · mapa · stats · corr · scatter · rank · continentes · tabela
    U->>DOM: muda filtro / clica país
    DOM->>APP: muta APP.f / APP.metric
    APP->>renderAll: renderAll()
```

---

### Veja também
- [Estado e render](Estado-e-Render)
- [Parsing de CSV](Parsing-de-CSV)
- [Controles e filtros](Controles-e-Filtros)
