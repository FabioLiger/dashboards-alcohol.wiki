[Início](Home) › Dados › Regras de cabeçalho

# Regras de cabeçalho

> Como `buildDataset` decide qual coluna é país, cerveja, destilados, vinho, total e continente —
> por regex (`HEAD_RULES`) e, quando falha, por heurística de coluna numérica.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1168–L1236 |
| **Páginas relacionadas** | [Parsing de CSV](Parsing-de-CSV) · [Formato do CSV](Formato-do-CSV) · [Conciliação de países](Conciliação-de-Países) |

## `HEAD_RULES` — casamento por regex

`index.html` L1168. Cada par `[campo, regex]` é testado contra o **cabeçalho normalizado** (minúsculo,
NFD sem diacríticos). A **primeira** regra que casa vence, e cada campo é preenchido só uma vez.

```js
const HEAD_RULES = [
  ['continent', /^(continent|continente|regiao|região|region)/],
  ['country',   /(country|pais|país|nation|na[cç][aã]o|territor)/],
  ['beer',      /(beer|cerveja)/],
  ['spirit',    /(spirit|destilad|licor|liquor|cacha|vodka)/],
  ['wine',      /(wine|vinho)/],
  ['total',     /(total|litre|liter|litro|alcohol|[aá]lcool|puro|pure)/]
];
```

> [!NOTE]
> O cabeçalho é normalizado com NFD antes do teste, então as regras podem ser escritas sem acento
> (`região` casa `regiao`). A ordem importa: `continent` é testado antes de `country` para não
> confundir "região" com "país".

## Ordem de resolução

```mermaid
flowchart TD
    H[cabeçalho normalizado] --> R{HEAD_RULES casa cada campo?}
    R --> C{country identificado?}
    C -->|não| HC[1ª coluna não-numérica vira country + aviso]
    C -->|sim| M{alguma métrica identificada?}
    HC --> M
    M -->|nenhuma| HM[até 4 colunas numéricas → beer,spirit,wine,total + aviso]
    M -->|sim| OK[colunas definidas]
    HM --> OK
```

## Heurística de fallback

Quando o cabeçalho não basta, `buildDataset` recorre à natureza dos dados:

- **`isNumCol(i)`** (L1194) — amostra as **primeiras 40 linhas** de dados; a coluna é numérica se
  mais de **80%** dos valores não-vazios parseiam por [`num`](Parsing-de-CSV#num--número-tolerante).
- **País ausente** (L1200) — usa a 1ª coluna **não-numérica**; se não houver, erro *"Não encontrei
  uma coluna de país"*. Aviso: `Coluna de país não identificada pelo cabeçalho — usei <b>X</b>`.
- **Métricas ausentes** (L1207) — pega as até 4 primeiras colunas numéricas (exceto país) e as
  associa na ordem `beer, spirit, wine, total`. Aviso lista o mapeamento aplicado.

## Continente

Se há coluna `continent`, o valor passa por
[`normalizeContinent`](Parsing-de-CSV#builddataset--montagem-final) (mapa PT/EN → forma
canônica). Se vazio ou irreconhecível, herda do `GEO_REF`; se nem isso, vira `'Não classificado'`.

## Avisos ao usuário

Todos os desvios do caminho feliz empilham em `ds.warnings` (com HTML **escapado** por
[`esc`](Referência-de-Funções#esc)) e aparecem no banner `#warn` após o import
([`loadText`](Referência-de-Funções#loadtext) L1431–L1433). Exemplos:

| Situação | Aviso |
|---|---|
| País por heurística | "usei **NomeDaColuna**". |
| Métricas por posição | "associei as colunas numéricas na ordem: **A**→Cerveja, …". |
| Países sem match geográfico | "Sem correspondência na base geográfica (mantidos nas estatísticas, ausentes do mapa): …". |

> [!TIP]
> Os avisos são a principal ferramenta de diagnóstico de importação. Se um painel parece "errado"
> após importar, **leia o banner `#warn`** — quase sempre explica um mapeamento inesperado de coluna.

---

### Veja também
- [Formato do CSV](Formato-do-CSV)
- [Conciliação de países](Conciliação-de-Países)
- [Parsing de CSV](Parsing-de-CSV)
