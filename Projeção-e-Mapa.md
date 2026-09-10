[Início](Home) › Módulos › Projeção e mapa

# Projeção e mapa

> A projeção Equal Earth em forma fechada, o decodificador de TopoJSON escrito à mão e o corte no
> antimeridiano que impede a "faixa horizontal" de Rússia e Fiji. Depois, como o mapa é montado
> uma vez e repintado a cada render.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1054–L1124, L1640–L1758 |
| **Páginas relacionadas** | [Referência geográfica e chaves](Referência-Geográfica-e-Chaves) · [Render dos painéis](Render-dos-Painéis) · [ADR-002](ADR-002-Projeção-e-Geometria-à-Mão) |

## Sumário

- [Equal Earth](#equalearth)
- [Decodificação do TopoJSON](#decodificação-do-topojson)
- [Corte no antimeridiano](#corte-no-antimeridiano)
- [Enquadramento](#enquadramento)
- [Montagem e interação do mapa](#montagem-e-interação-do-mapa)

## `equalEarth`

`index.html` L1056. Projeção **Equal Earth** (Šavrič, Patterson & Jenny, 2018) — pseudocilíndrica
equivalente (preserva área), em forma fechada. Coeficientes em `EE` (L1055):
`A1=1.340264, A2=-0.081106, A3=0.000893, A4=0.003796, M=√3/2`.

```js
function equalEarth(lon, lat){
  const l = lon*Math.PI/180, p = lat*Math.PI/180;
  const t = Math.asin(Math.max(-1, Math.min(1, EE.M*Math.sin(p))));  // latitude paramétrica
  const t2 = t*t, t6 = t2*t2*t2;
  const x = l*Math.cos(t) / (EE.M*(EE.A1 + 3*EE.A2*t2 + t6*(7*EE.A3 + 9*EE.A4*t2)));
  const y = t*(EE.A1 + EE.A2*t2 + t6*(EE.A3 + EE.A4*t2));
  return [x, y];  // coordenadas no plano da projeção (não em pixels)
}
```

- O `clamp` em `Math.asin(...)` evita `NaN` por erro de ponto flutuante nos polos.
- Devolve coordenadas **do plano da projeção**; a conversão para pixels é feita em `buildPaths`.

## Decodificação do TopoJSON

TopoJSON codifica geometrias como **arcos compartilhados** com deltas quantizados. Duas funções o
decodificam:

### `decodeArcs(topo)` — L1066

Desfaz a quantização delta e aplica a transformação afim (`scale`/`translate`):

```js
return arc.map(d => { x += d[0]; y += d[1]; return [x*sx+tx, y*sy+ty]; });
```

Cada arco é uma soma cumulativa dos deltas — daí `x`/`y` acumularem dentro do `map`.

### `ringOf(arcs, idx)` — L1073

Monta um anel a partir de uma lista de índices de arco. Convenção do TopoJSON: **índice negativo =
arco invertido**, resolvido por `arcs[~i].slice().reverse()` (bit-not: `~(-1) === 0`, `~(-2) === 1`).
A concatenação pula o primeiro ponto de arcos subsequentes (`k = pts.length ? 1 : 0`) para não
duplicar vértices na emenda.

## Corte no antimeridiano

`buildPaths(topo, W, H, pad)` (L1082) gera o atributo `d` de cada país. O trecho crítico está em
L1104–L1109:

```js
for (const p of pts){
  // corte no antimeridiano: evita a faixa horizontal em Rússia/Fiji
  if (prevLon != null && Math.abs(p[0] - prevLon) > 180){
    if (seg) d += seg + 'Z';
    seg = ''; prev = null;   // fecha o subpath e começa outro
  }
  prevLon = p[0];
  ...
}
```

> [!WARNING]
> **Não remova o corte no antimeridiano.** Rússia e Fiji cruzam ±180°; sem fechar o subpath quando
> o salto de longitude passa de 180°, o traço volta atravessando o mapa inteiro numa faixa
> horizontal. O **bbox largo** dessas geometrias é legítimo — não é o bug. Isto está registrado em
> [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) e em [Invariantes](Invariantes).

Outras otimizações em `buildPaths`:
- **Arredondamento** a 1 casa decimal (`Math.round(q*10)/10`) encurta o `d`.
- **Descarte de vértices quase colineares/coincidentes** (`< 0.15` px de distância, L1113).
- **Antártida e Fr. S. Antarctic Lands são puladas** (L1097) — a projeção corta a −60° de latitude.

## Enquadramento

O `viewBox` do SVG é `0 0 1000 500` (`MAP_W`×`MAP_H`). `buildPaths` calcula a escala `s` para
caber o mundo (de `(-180,83)` a `(180,-60)`) dentro de `W×H` menos o `pad`, e centraliza com
`ox`/`oy` (L1087–L1092). A conversão final para pixels inverte o eixo Y (SVG cresce para baixo):
`(y0 - p[1]) * s + oy`.

## Montagem e interação do mapa

### `buildMapOnce()` — L1640

Constrói os paths **uma única vez** e guarda em `MAP_PATHS` (array) e `MAP_NODES`
(`Map<chave, <path>>`). Cada `<path>` recebe `p.__c = c` (metadado do país) para o tooltip e o
clique. Reconstruir a geometria a cada render seria caro — ver [Estado e render](Estado-e-Render).

### `renderMap(rows)` — L1666

Só **repinta** os nós existentes:

1. indexa as linhas por `canonK` (só as com valor na métrica);
2. calcula quebras — [`quantileBreaks`](Referência-de-Funções#quantilebreaks) (6 classes) se
   `mapScale==='quantile'` e há ≥6 valores; senão escala linear;
3. `colorOf(v)` → [`rampColor`](Referência-de-Funções#rampcolor) (azul→citron);
4. cada nó ganha `fill`, e as classes `hit`/`dim`/`on` (fixado);
5. atualiza legenda (`#legMin`/`#legMax`/`#legScale`) e subtítulo.

### `wireMapInteractions(svg, g)` — L1703

- **Zoom** (roda do mouse) — `zoomAt(cx, cy, f)`, fator 1,22; limita `k` a [1, 9]; volta a `x=y=0`
  quando `k===1`.
- **Pan** (arrastar) — pointer events; `drag.moved` distingue arrasto de clique.
- **Clique** (`moved < 4`px) — [`clickCountry`](Referência-de-Funções#clickcountry) fixa/desfixa o país.
- **Tooltip** — `pointerover`/`pointermove` mostram [`countryTip`](Referência-de-Funções#countrytip).
- **Botões** `#zIn`/`#zOut`/`#zRst` — zoom no centro e reenquadrar.

```mermaid
flowchart TD
    WT[WORLD_TOPO] --> BP[buildPaths] --> MP[MAP_PATHS + MAP_NODES]
    MP --> RM[renderMap: repinta fill/classes]
    RM --> LEG[legenda + subtítulo]
    MP --> WI[wireMapInteractions: zoom/pan/click/tip]
```

---

### Veja também
- [Referência geográfica e chaves](Referência-Geográfica-e-Chaves)
- [Render dos painéis](Render-dos-Painéis)
- [ADR-002 — Projeção e geometria à mão](ADR-002-Projeção-e-Geometria-à-Mão)
