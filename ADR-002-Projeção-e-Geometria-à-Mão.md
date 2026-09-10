[Início](Home) › Decisões › ADR-002

# ADR-002 — Projeção e geometria escritas à mão

> Status: **aceita e em vigor**. Consequência direta de [ADR-001](ADR-001-Arquivo-Único-Autocontido).

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1054–L1124 |
| **Páginas relacionadas** | [Projeção e mapa](Projeção-e-Mapa) · [ADR-001](ADR-001-Arquivo-Único-Autocontido) · [Invariantes](Invariantes) |

## Contexto

O painel precisa de um mapa-múndi coroplético. A solução usual seria d3-geo + topojson-client, mas
isso contraria a [invariante de "sem CDN/dependência em runtime"](ADR-001-Arquivo-Único-Autocontido).

## Decisão

Implementar à mão:
- a **projeção Equal Earth** em forma fechada ([`equalEarth`](Referência-de-Funções#equalearth));
- o **decoder de TopoJSON** (arcos delta, índices negativos) —
  [`decodeArcs`/`ringOf`](Projeção-e-Mapa#decodificação-do-topojson);
- a montagem de paths com **corte no antimeridiano** ([`buildPaths`](Referência-de-Funções#buildpaths)).

Embutir apenas a **geometria** Natural Earth 110m como `WORLD_TOPO`.

## Consequências

**Positivas**
- Zero dependências para o mapa; funciona offline.
- Controle total sobre performance (arredondamento, descarte de vértices, build único).

**Negativas / custos**
- Código matemático denso, com armadilhas (o corte no antimeridiano é obrigatório —
  [invariante](Invariantes)).
- Sem os recursos prontos de d3 (graticule, outras projeções, hit-testing sofisticado).

## Armadilhas registradas

> [!WARNING]
> Remover o corte no antimeridiano faz Rússia/Fiji desenharem uma faixa horizontal atravessando o
> mapa. O bbox largo dessas geometrias é legítimo. Ver
> [Projeção e mapa](Projeção-e-Mapa#corte-no-antimeridiano).

---

### Veja também
- [Projeção e mapa](Projeção-e-Mapa)
- [ADR-001 — Arquivo único autocontido](ADR-001-Arquivo-Único-Autocontido)
- [Invariantes](Invariantes)
