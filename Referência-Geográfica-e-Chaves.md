[Início](Home) › Módulos › Referência geográfica e chaves

# Referência geográfica e chaves

> `key()` canonicaliza nomes de país; `GEO_REF` mapeia esses nomes para continente + nome oficial;
> `TOPO_ALIAS` reconcilia os nomes da malha Natural Earth. Juntos, são a única ponte de nomes
> entre o CSV, a geografia e o mapa.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L935–L1052 |
| **Páginas relacionadas** | [Conciliação de países](Conciliação-de-Países) · [Projeção e mapa](Projeção-e-Mapa) · [Parsing de CSV](Parsing-de-CSV) |

## `key(s)` — o canonicalizador

`index.html` L935. Recebe um nome e devolve uma **chave canônica** minúscula, sem acento nem
pontuação. É a *única* chave de junção do projeto.

```js
function key(s){
  return String(s || '')
    .normalize('NFD').replace(new RegExp('[\\u0300-\\u036f]','g'), '')  // remove diacríticos
    .toLowerCase()
    .replace(/&/g, ' and ')            // & → and
    .replace(/\bst\.?\b/g, 'saint')    // st. → saint
    .replace(/\bdem\.?\b|\bdemocratic\b/g, 'dem')
    .replace(/\brep\.?\b|\brepublic\b/g, 'rep')
    .replace(/\bis\.?\b|\bislands?\b/g, 'islands')
    .replace(/\bthe\b|\bof\b/g, ' ')   // descarta the/of
    .replace(/[^a-z0-9]+/g, '');       // tira o resto
}
```

Passo a passo:

1. **NFD + remoção de diacríticos** — `"Perú"` → `"peru"`, `"Côte d'Ivoire"` → `"cote divoire"`.
2. **Minúsculo.**
3. **Normalizações semânticas** — `&`→`and`, `st.`→`saint`, `dem./democratic`→`dem`,
   `rep./republic`→`rep`, `is./island(s)`→`islands`; descarta `the`/`of`.
4. **Colapso alfanumérico** — remove tudo que não for `[a-z0-9]`.

Exemplos:

| Entrada | `key()` |
|---|---|
| `Estados Unidos` | `estadosunidos` |
| `United States of America` | `unitedstatesamerica` |
| `St. Kitts & Nevis` | `saintkittsandnevis` |
| `Dem. Rep. Congo` | `demrepcongo` |
| `Côte d'Ivoire` | `cotedivoire` |

> [!WARNING]
> A remoção de diacríticos usa `new RegExp('[\\u0300-\\u036f]','g')`, **não** um literal
> `/[̀-ͯ]/g`. Motivo: `sed`/`perl` neste ambiente já corromperam o literal (o `̀` virou `0300`).
> Mantenha a forma `new RegExp`. Ver [Contribuindo](Contribuindo) e
> [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md).

## `GEO_REF` — o dicionário geográfico

`index.html` L975, uma IIFE que devolve um `Map`. Construção em duas fases:

1. **Base canônica** (L976–L1006): ~200 países agrupados por continente em `byCont`. Para cada
   nome, `map.set(key(nome), { continent, name })`.
2. **Aliases** (L1009–L1039): objeto `alias` com variantes PT/EN (`'Alemanha':'Germany'`,
   `'EUA':'USA'`, `'Rússia':'Russian Federation'`, …). Cada apelido aponta para a **mesma**
   entrada canônica: `map.set(key(apelido), map.get(key(alias[apelido])))`.

`geoLookup(name)` (L1052) = `GEO_REF.get(key(name)) || null`.

> [!NOTE]
> `GEO_REF` contém **apenas metadado** (continente + nome). **Nenhum número de consumo** — isso é
> [invariante 1](Invariantes#1-nenhum-dado-de-consumo-hard-coded).

### Continentes cobertos

África, Ásia, Europa, América do Norte, América do Sul, Oceania. Países sem match caem em
**"Não classificado"** (`CONT_ORDER`, L960). A ordem de exibição segue `CONT_ORDER`.

## `TOPO_ALIAS` — nomes da malha

`index.html` L1044. A malha Natural Earth usa grafias próprias (`'United States of America'`,
`'Dem. Rep. Congo'`, `'W. Sahara'`, `'eSwatini'`). `TOPO_ALIAS` mapeia cada uma para o nome
canônico do `GEO_REF`, aplicado em [`buildPaths()`](Referência-de-Funções#buildpaths) (L1120):
`const canon = TOPO_ALIAS[nm] || nm`.

## Fluxo de junção

```mermaid
flowchart LR
    CSVn["nome no CSV<br/>(ex.: 'Rússia')"] -->|key| K1[chave]
    K1 -->|GEO_REF.get| REF["{continent, name:'Russian Federation'}"]
    REF -->|key name| CK[canonK]
    TOPOn["nome na malha<br/>(ex.: 'Russia')"] -->|TOPO_ALIAS| CANON["'Russian Federation'"]
    CANON -->|key| MK[chave do path]
    CK -.mesma chave.-> MK
    MK --> PAINT[país pintado no mapa]
```

O país só pinta no mapa quando `canonK` da linha do CSV **coincide** com a `key` do path da malha.
Se as duas pontas não convergirem para a mesma chave canônica, o país fica cinza (`--nodata`) mas
**permanece** em todas as estatísticas. Ver [Conciliação de países](Conciliação-de-Países).

## Como adicionar uma conciliação nova

1. Descubra a grafia exata no CSV e na malha.
2. Se o nome do CSV é uma variante PT/EN → adicione ao objeto `alias` em `GEO_REF` (L1009).
3. Se a divergência é da malha Natural Earth → adicione a `TOPO_ALIAS` (L1044).
4. **Nunca** descarte a linha do país — a regra é "sem match some do mapa, nunca das estatísticas".

---

### Veja também
- [Conciliação de países](Conciliação-de-Países)
- [Projeção e mapa](Projeção-e-Mapa)
- [Regras de cabeçalho](Regras-de-Cabeçalho)
