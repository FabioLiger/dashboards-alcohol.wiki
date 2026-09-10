[Início](Home) › Dados › Formato do CSV

# Formato do CSV

> O que o painel espera de uma planilha: colunas, separadores, decimais e a amostra de referência.
> A detecção é flexível — cabeçalhos PT/EN em qualquer ordem, separador e decimal automáticos.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dados/drinks.csv`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dados/drinks.csv) (194 linhas); [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1168–L1236 |
| **Páginas relacionadas** | [Regras de cabeçalho](Regras-de-Cabeçalho) · [Parsing de CSV](Parsing-de-CSV) · [Conciliação de países](Conciliação-de-Países) |

## Amostra de referência

[`Dados/drinks.csv`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dados/drinks.csv) — 193 países, formato clássico do dataset "drinks":

```csv
country,beer_servings,spirit_servings,wine_servings,total_litres_of_pure_alcohol
Afghanistan,0,0,0,0.0
Albania,89,132,54,4.9
Algeria,25,0,14,0.7
Andorra,245,138,312,12.4
```

## Colunas reconhecidas

| Campo interno | Rótulos aceitos (regex PT/EN) | Unidade |
|---|---|---|
| `country` | country, pais, país, nation, nação, territor… | — |
| `beer` | beer, cerveja | porções/ano |
| `spirit` | spirit, destilad, licor, liquor, cacha, vodka | porções/ano |
| `wine` | wine, vinho | porções/ano |
| `total` | total, litre, liter, litro, alcohol, álcool, puro, pure | litros/ano |
| `continent` (opcional) | continent, continente, regiao, região, region | — |

As regras completas estão em [`HEAD_RULES`](Regras-de-Cabeçalho).

## Regras de detecção

| Aspecto | Comportamento |
|---|---|
| **Separador** | Detectado por [`sniffDelim`](Parsing-de-CSV#sniffdelim--detecção-de-separador): `,` `;` `tab` `\|`. |
| **Decimal** | `.` ou `,`; [`num`](Parsing-de-CSV#num--número-tolerante) trata milhar também. |
| **Ordem das colunas** | Livre — casadas por regex, não por posição. |
| **Cabeçalho PT ou EN** | Ambos reconhecidos. |
| **Coluna `continent`** | Opcional; inferida do `GEO_REF` quando ausente. |
| **BOM / aspas** | Removidos/tratados no parser. |
| **Valores vazios** | `na`, `n/a`, `null`, `nan`, `-`, `--`, vazio → `null`. |

## Semântica dos números

- **Porções (beer/spirit/wine):** consumo per capita/ano da população 15+ (rodapé `index.html` L816).
- **Total:** litros de álcool puro per capita/ano.
- Valores nulos contam como **ausentes** nas estatísticas (não como zero).

> [!TIP]
> Você pode importar planilhas com **outras métricas**: se os cabeçalhos não casarem, o painel
> associa as até 4 primeiras colunas numéricas às posições cerveja/destilados/vinho/total e avisa.
> Os rótulos exibidos serão os fixos de `METRIC_DEF`, mas os dados são os seus. Ver
> [Regras de cabeçalho](Regras-de-Cabeçalho#heurística-de-fallback).

## Requisitos mínimos

- Pelo menos **2 linhas** (cabeçalho + 1 dado).
- Uma coluna de **país** (identificada ou a 1ª não-numérica).
- Pelo menos **1 coluna numérica** de consumo.

Falhar qualquer um → erro amigável via toast; ver [Troubleshooting](Troubleshooting).

---

### Veja também
- [Regras de cabeçalho](Regras-de-Cabeçalho)
- [Conciliação de países](Conciliação-de-Países)
- [Parsing de CSV](Parsing-de-CSV)
