[Início](Home) › Módulos › Parsing de CSV

# Parsing de CSV

> Como o texto bruto de uma planilha vira um `dataset` estruturado: detecção de separador,
> parser tolerante a aspas, conversão numérica robusta a formatos PT/EN e montagem das linhas.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1126–L1249 |
| **Páginas relacionadas** | [Regras de cabeçalho](Regras-de-Cabeçalho) · [Formato do CSV](Formato-do-CSV) · [Conciliação de países](Conciliação-de-Países) |

## Sumário

- [`sniffDelim` — detecção de separador](#sniffdelim--detecção-de-separador)
- [`parseCSV` — máquina de estados](#parsecsv--máquina-de-estados)
- [`num` — número tolerante](#num--número-tolerante)
- [`buildDataset` — montagem final](#builddataset--montagem-final)
- [Casos de borda](#casos-de-borda)

## `sniffDelim` — detecção de separador

`index.html` L1127. Fareja o separador olhando **só a primeira linha não-vazia** e escolhe, entre
`,` `;` `tab` `|`, o que produz mais campos.

```js
function sniffDelim(text){
  const line = text.split(/\r?\n/).find(l => l.trim()) || '';
  const cand = [',', ';', '\t', '|'];
  let best = ',', bestN = -1;
  for (const c of cand){ const n = line.split(c).length - 1; if (n > bestN){ bestN = n; best = c; } }
  return best;
}
```

- **Complexidade:** O(L) sobre o comprimento da primeira linha.
- **Empate:** o primeiro candidato com a maior contagem vence — a ordem `, ; \t |` é a preferência.
- **Borda:** arquivo de uma coluna só → nenhum separador aparece → cai no default `,` (inócuo).

## `parseCSV` — máquina de estados

`index.html` L1137. Parser de CSV caractere-a-caractere, com suporte a aspas e aspas escapadas
(`""`). Remove BOM inicial (`﻿`) e ignora `\r`.

```mermaid
stateDiagram-v2
    [*] --> Campo
    Campo --> DentroAspas: caractere "
    DentroAspas --> Campo: caractere " (fim)
    DentroAspas --> DentroAspas: "" → aspa literal
    Campo --> NovoCampo: separador D
    Campo --> NovaLinha: \n
    NovoCampo --> Campo
    NovaLinha --> Campo
```

Ao final (L1153) filtra linhas totalmente vazias: `rows.filter(r => r.some(v => String(v).trim() !== ''))`.

> [!NOTE]
> O separador é fixado **uma vez** por `sniffDelim` e usado no arquivo inteiro. Planilhas com
> separador misto entre linhas não são suportadas — é uma simplificação consciente.

## `num` — número tolerante

`index.html` L1156. Converte string em número lidando com `1.234,5` (PT), `1,234.5` (EN), `12%`,
espaços, e sentinelas de vazio (`na`, `n/a`, `null`, `nan`, `-`, `--`). Retorna `null` quando não
há número.

Lógica de decimal/milhar (o trecho mais sutil):

| Entrada | `dot` vs `com` | Resultado |
|---|---|---|
| `1.234,5` | vírgula depois do ponto | ponto=milhar, vírgula=decimal → `1234.5` |
| `1,234.5` | ponto depois da vírgula | vírgula=milhar → `1234.5` |
| `1,234` | só vírgula, 3 dígitos após e padrão de milhar | milhar → `1234` |
| `1,5` | só vírgula, não é padrão de milhar | decimal → `1.5` |
| `1.234` | só ponto, 3 dígitos após e padrão de milhar | milhar → `1234` |
| `1.5` | só ponto, não é padrão de milhar | mantém → `1.5` |

> [!WARNING]
> A regra do ponto como separador de milhar (`1.234` → `1234`) foi um **fix explícito** (commit
> `25c1852`, *trata ponto como separador de milhar em num()*). Ela só age quando o padrão
> `^\d{1,3}(\.\d{3})+$` casa; `1.5` e `12.34` continuam decimais. Ao mexer aqui, teste os seis
> casos da tabela acima. Ver [Troubleshooting](Troubleshooting).

## `buildDataset` — montagem final

`index.html` L1178. Orquestra tudo e devolve `{ rows, metrics, warnings, cols, head, fileName, unmapped }`.

Passo a passo:

1. `parseCSV(text)`; erro se houver menos de 2 linhas.
2. Normaliza o cabeçalho (trim, minúsculo, NFD sem diacríticos).
3. Casa colunas por [`HEAD_RULES`](Regras-de-Cabeçalho) (regex PT/EN, primeira que casa vence).
4. Se **country** não foi identificado → usa a primeira coluna **não numérica** (heurística
   `isNumCol`, amostra as primeiras 40 linhas, exige >80% numéricas) e empilha aviso.
5. Se **nenhuma métrica** foi identificada → associa as até 4 primeiras colunas numéricas na ordem
   `beer, spirit, wine, total` e empilha aviso.
6. Para cada linha: obtém `name`, deduplica por `key(name)`, resolve continente
   (coluna → `normalizeContinent` → `GEO_REF` → `'Não classificado'`), parseia as métricas.
7. País sem correspondência geográfica entra em `unmapped` (mantido nas estatísticas, ausente do mapa).

## Casos de borda

| Caso | Comportamento |
|---|---|
| Cabeçalho ausente/irreconhecível | Heurística numérica + aviso no banner `#warn`. |
| País duplicado | Só a **primeira** ocorrência entra (`seen` Set, L1216). |
| Célula de consumo vazia/`n/a` | Vira `null`; conta como ausente nas estatísticas. |
| Coluna `continent` presente | Usada com prioridade, após `normalizeContinent`. |
| Arquivo só com cabeçalho | Erro: *"não tem linhas de dados suficientes"*. |
| Nenhuma coluna numérica | Erro: *"Nenhuma coluna numérica de consumo foi encontrada"*. |

Todos os avisos e erros são exibidos ao usuário — os avisos no banner `#warn`
([`loadText`](Referência-de-Funções#loadtext) L1431–L1433) e os erros via
[`toast(..., true)`](Referência-de-Funções#toast).

---

### Veja também
- [Regras de cabeçalho](Regras-de-Cabeçalho)
- [Conciliação de países](Conciliação-de-Países)
- [Tratamento de entrada / XSS](Segurança-Tratamento-de-Entrada-XSS)
