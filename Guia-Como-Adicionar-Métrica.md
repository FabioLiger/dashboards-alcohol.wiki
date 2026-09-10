[Início](Home) › Guias › Como adicionar uma métrica

# Como adicionar uma métrica

> Como introduzir um novo tipo de consumo (além de cerveja/destilados/vinho/total), do
> reconhecimento de coluna ao render. Envolve `METRIC_DEF`, `METRIC_SEQ` e `HEAD_RULES`.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L962–L969, L1168–L1214 |
| **Páginas relacionadas** | [Regras de cabeçalho](Regras-de-Cabeçalho) · [Render dos painéis](Render-dos-Painéis) · [Parsing de CSV](Parsing-de-CSV) |

## O que define uma métrica

Três estruturas no núcleo:

| Estrutura | Linha | Papel |
|---|---|---|
| `METRIC_DEF` | L963 | `{key, label, full, unit, color}` por métrica. |
| `METRIC_SEQ` | L969 | ordem canônica das métricas (`['beer','spirit','wine','total']`). |
| `HEAD_RULES` | L1168 | regex que casa a coluna do CSV com a métrica. |

## Passo a passo (ex.: adicionar `cider`/sidra)

### 1. `METRIC_DEF`

```js
cider: { key:'cider', label:'Sidra', full:'Porções de sidra', unit:'porções/ano', color:'#C86FA0' },
```

Escolha uma cor que contraste nos dois temas e no scatter/continentes.

### 2. `METRIC_SEQ`

Inclua `'cider'` na ordem desejada:

```js
const METRIC_SEQ = ['beer','spirit','wine','cider','total'];
```

> [!NOTE]
> `METRIC_SEQ` também governa o **fallback por posição**: quando os cabeçalhos não são reconhecidos,
> as colunas numéricas são associadas nesta ordem (L1210). Mantenha `total` por último se ele deve
> receber a "sobra".

### 3. `HEAD_RULES`

Adicione a regra antes de `total` (a ordem importa — a primeira que casa vence):

```js
['cider', /(cider|sidra|maca|maçã)/],
```

### 4. Verifique os consumidores

A maioria dos renderizadores itera `APP.ds.metrics` e usa `METRIC_DEF[m]`, então **absorvem a nova
métrica automaticamente**: [`renderStatTable`](Referência-de-Funções#renderstattable),
[`renderCorr`](Referência-de-Funções#rendercorr),
[`buildMetricSeg`](Referência-de-Funções#buildmetricseg),
[`buildScatterSegs`](Referência-de-Funções#buildscattersegs),
[`countryTip`](Referência-de-Funções#countrytip), tabela e chat.

Pontos a conferir:
- [`renderContinents`](Referência-de-Funções#rendercontinents) usa as métricas **exceto `total`**
  como "mix". Uma métrica nova de bebida entra no mix; uma métrica agregada como `total` deve ficar
  fora — ajuste o filtro `x !== 'total'` (L1976) se criar outro agregado.
- A **precisão decimal adaptativa** (`d.max < 30 ? 2 : …`) vale para qualquer métrica.

## Limitações

> [!WARNING]
> Hoje o núcleo assume **até 4 métricas** no fallback por posição (`nums…slice(0, 4)`, L1208).
> Passar de 4 métricas exige revisar esse limite. Com cabeçalhos reconhecidos por `HEAD_RULES`, não
> há esse teto — o limite é só do caminho heurístico.

## Checklist

- [ ] `METRIC_DEF` com label/full/unit/color.
- [ ] `METRIC_SEQ` na ordem certa.
- [ ] `HEAD_RULES` com regex PT/EN antes de `total`.
- [ ] Conferido `renderContinents` (mix × agregado).
- [ ] Testado com CSV que tem a coluna nova e com um que não tem.

---

### Veja também
- [Regras de cabeçalho](Regras-de-Cabeçalho)
- [Render dos painéis](Render-dos-Painéis)
- [Como adicionar um filtro](Guia-Como-Adicionar-Filtro)
