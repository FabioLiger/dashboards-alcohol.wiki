[Início](Home) › Dados › Conciliação de países

# Conciliação de países

> Como o nome de um país no CSV vira uma chave canônica, encontra seu continente e nome oficial, e
> casa (ou não) com a geometria do mapa. A regra de ouro: sem match, some do mapa, **nunca** das
> estatísticas.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L935–L1052, L1216–L1233, L1120 |
| **Páginas relacionadas** | [Referência geográfica e chaves](Referência-Geográfica-e-Chaves) · [Projeção e mapa](Projeção-e-Mapa) · [Regras de cabeçalho](Regras-de-Cabeçalho) |

## As duas pontas e a chave do meio

O casamento com o mapa depende de duas pontas convergirem para a **mesma chave canônica**
([`key()`](Referência-Geográfica-e-Chaves#keys--o-canonicalizador)):

```mermaid
flowchart LR
    subgraph CSV["Ponta A · CSV"]
        A1["'Rússia'"] -->|key + alias GEO_REF| A2["canonK: key('Russian Federation')"]
    end
    subgraph TOPO["Ponta B · malha Natural Earth"]
        B1["'Russia'"] -->|TOPO_ALIAS| B2["'Russian Federation'"] -->|key| B3["k do path"]
    end
    A2 -.precisa ser igual.-> B3
    A2 --> PAINT{iguais?}
    B3 --> PAINT
    PAINT -->|sim| ON[país pintado]
    PAINT -->|não| OFF["cinza --nodata, mas nas estatísticas"]
```

## Ponta A — CSV → linha do dataset

Em `buildDataset` (L1216–L1229), cada linha vira:

```js
{ name,                         // nome como veio no CSV
  k: key(name),                 // chave para deduplicação
  canonK: ref ? key(ref.name) : k,  // chave canônica (do GEO_REF, ou k se sem match)
  continent, values }
```

- `ref = geoLookup(name)` — busca no `GEO_REF` (base + aliases PT/EN).
- Com match, `canonK` = chave do **nome oficial** (`ref.name`), garantindo alinhamento com a malha.
- Sem match, `canonK = k` e o nome entra em `ds.unmapped`.

## Ponta B — malha → path

Em `buildPaths` (L1120): `const canon = TOPO_ALIAS[nm] || nm; ... k: key(canon)`. A malha usa
grafias próprias; `TOPO_ALIAS` as traduz para o nome canônico antes de gerar a chave.

## O casamento no mapa

[`renderMap`](Referência-de-Funções#rendermap) indexa as linhas por `canonK` e pinta o path cuja
`k` bate. Se as duas pontas não convergem, o path fica `--nodata` (cinza) mas a linha **continua**
em KPIs, estatística, correlação, dispersão, ranking, continentes e tabela.

> [!IMPORTANT]
> **Nunca descarte a linha de um país sem match geográfico.** Ele deve permanecer em todas as
> estatísticas e só sumir do mapa. É [invariante](Invariantes) do projeto e está
> codificado no fluxo (`unmapped` guarda os nomes só para o aviso).

## Deduplicação

Países repetidos (mesma `key`) entram só na **primeira** ocorrência (`seen` Set, L1216). Útil quando
a planilha tem linhas duplicadas ou variações do mesmo nome.

## Adicionar uma conciliação

| Divergência | Onde corrigir |
|---|---|
| Variante PT/EN do CSV (ex.: "Holanda") | objeto `alias` em `GEO_REF` (L1009). |
| Grafia da malha Natural Earth (ex.: "Dem. Rep. Congo") | `TOPO_ALIAS` (L1044). |
| País novo (não existe na base) | acrescentar ao continente certo em `byCont` (L976). |

Sempre teste importando o CSV e conferindo: o país aparece **colorido** no mapa e **presente** na
tabela? O aviso de "sem correspondência" sumiu? Ver [Como rodar](Como-Rodar).

## Exemplos reais do código

| No CSV | canonK resolvido | Na malha | Casa? |
|---|---|---|---|
| `Brasil` | `brazil` (alias→Brazil) | `Brazil` | ✅ |
| `EUA` / `Estados Unidos` | `usa` (alias→USA) | `United States of America`→USA | ✅ |
| `Rússia` | `russianfederation` | `Russia`→Russian Federation | ✅ |
| `Congo (Kinshasa)` | `drcongo` | `Dem. Rep. Congo`→DR Congo | ✅ |
| país fora da base | própria `key` | (sem path) | ❌ mapa, ✅ estatística |

---

### Veja também
- [Referência geográfica e chaves](Referência-Geográfica-e-Chaves)
- [Projeção e mapa](Projeção-e-Mapa)
- [Invariantes](Invariantes)
