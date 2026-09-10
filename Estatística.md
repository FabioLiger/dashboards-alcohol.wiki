[Início](Home) › Módulos › Estatística

# Estatística

> O núcleo estatístico: descritivas (`describe`), correlação de Pearson, p-valor por z de Fisher e
> η² (fração da variância explicada pelo continente). Tudo em funções puras, alimentando KPIs,
> tabela, correlação e dispersão.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1251–L1310 |
| **Páginas relacionadas** | [Render dos painéis](Render-dos-Painéis) · [Glossário](Glossário) · [Referência de funções](Referência-de-Funções) |

## Sumário

- [`describe`](#clean-e-describe)
- [`pearson`](#pearson)
- [`pValue` (z de Fisher)](#pvalue--z-de-fisher)
- [`etaSquared`](#etasquared)
- [Onde cada uma aparece](#onde-cada-uma-aparece)

## `clean` e `describe`

`clean(a)` (L1252) descarta `null`/não-finitos: `a.filter(v => v != null && isFinite(v))`.

`describe(arr)` (L1253) devolve `{ n, sum, mean, median, min, max, sd, cv, q1, q3 }` sobre os
valores limpos e **ordenados**:

- **Média** = soma/n.
- **Quantis** por interpolação linear: `q(p)` com `i=(n-1)·p`, interpolando entre `a[⌊i⌋]` e
  `a[⌈i⌉]` (mediana = `q(.5)`, Q1 = `q(.25)`, Q3 = `q(.75)`).
- **Variância amostral** (denominador **n−1**): `varS = Σ(v−mean)² / (n−1)`; `sd = √varS`. Com
  `n≤1`, `varS=0`.
- **CV** = `sd/mean` (ou `null` se média 0).
- Array vazio → todos os campos `null` (exceto `n=0`).

> [!NOTE]
> É **desvio-padrão amostral** (n−1), não populacional. Consistente entre a tabela de estatística,
> os KPIs e o contexto do chat. Ver [Render dos painéis](Render-dos-Painéis).

## `pearson`

`index.html` L1264. Coeficiente de correlação linear sobre **pares completos** (descarta quando
qualquer um dos dois é nulo):

- Exige `n ≥ 3`; senão `{ r:null, n }`.
- `r = Sxy / √(Sxx·Syy)`; se `Sxx` ou `Syy` for 0 (variância nula), `r=null`.
- Também devolve `slope`, `intercept`, `mx`, `my` — usados na **reta de regressão** do scatter
  ([`renderScatter`](Referência-de-Funções#renderscatter)).

Complexidade: O(n) em duas passadas (médias, depois somas cruzadas).

## `pValue` — z de Fisher

`index.html` L1280. p-valor **bicaudal aproximado** para a hipótese de correlação nula:

1. **Transformação z de Fisher:** `z = |atanh(r)|·√(n−3)`, com `r` grampeado em ±0,999999. Sob H₀,
   `atanh(r)` é aproximadamente normal com desvio `1/√(n−3)`.
2. **Cauda da normal padrão** por Abramowitz & Stegun 26.2.17 (aproximação polinomial de 5 termos).
3. Retorna `min(1, 2·p)`; `null` se `n < 4`.

```js
const z = Math.abs(0.5*Math.log((1+rr)/(1-rr))) * Math.sqrt(n - 3);
// A&S 26.2.17
const t = 1/(1 + 0.2316419*z);
const d = 0.3989422804014327 * Math.exp(-z*z/2);
const p = d*t*(0.319381530 + t*(-0.356563782 + t*(1.781477937 + t*(-1.821255978 + t*1.330274429))));
return Math.min(1, 2*p);
```

> [!NOTE]
> É uma **aproximação**, não um teste t exato. Adequada para a leitura qualitativa de significância
> (`*`/`**`/`***`) exibida na matriz de correlação. Os limiares: p<0,05 `*`, p<0,01 `**`, p<0,001 `***`.

## `etaSquared`

`index.html` L1291. η² mede a **fração da variância** de uma métrica que é explicada pelo
agrupamento por **continente** — o substituto honesto para "correlação com o país", que é
categórico e não entra em Pearson.

Fórmula (ANOVA de um fator):

$$\eta^2 = \frac{SS_{between}}{SS_{total}} = \frac{\sum_g n_g (\bar{x}_g - \bar{x})^2}{\sum_i (x_i - \bar{x})^2}$$

- Requer `n ≥ 3` e `≥ 2` grupos; senão `null`.
- Devolve `{ eta2, k, n }` (k = nº de continentes presentes).
- Exibido em `renderCorr` como "X% da variância entre países é explicada pelo continente".

## Onde cada uma aparece

| Função | Consumida em | Painel |
|---|---|---|
| `describe` | `renderKPIs`, `renderStatTable`, `renderContinents`, `chatContext`, `resetRange` | KPIs, estatística, continentes, chat, faixa |
| `pearson` | `renderCorr`, `renderScatter`, `chatContext` | correlação, dispersão, chat |
| `pValue` | `renderCorr`, `renderScatter` | correlação, dispersão |
| `etaSquared` | `renderCorr` | correlação (linha η²) |

```mermaid
flowchart LR
    ROWS[rows filtradas] --> D[describe]
    ROWS --> P[pearson]
    P --> PV[pValue]
    ROWS --> E[etaSquared]
    D --> KPI[KPIs / stat table]
    P --> CORR[matriz correlação]
    P --> SC[reta scatter]
    E --> CORR
```

---

### Veja também
- [Render dos painéis](Render-dos-Painéis)
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini)
- [Glossário](Glossário)
