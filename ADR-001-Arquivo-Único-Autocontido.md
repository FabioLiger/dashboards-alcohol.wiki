[Início](Home) › Decisões › ADR-001

# ADR-001 — Arquivo único autocontido

> Decisão implícita no código, reconstruída a partir de [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) e da estrutura
> do projeto. Status: **aceita e em vigor**.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md); [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) |
| **Páginas relacionadas** | [Stack e restrições](Stack-e-Restrições) · [Invariantes](Invariantes) · [ADR-002](ADR-002-Projeção-e-Geometria-à-Mão) |

## Contexto

A entrega precisa ser distribuível como um artefato simples, abrível por qualquer pessoa da área de
negócio, sem instalação, sem servidor obrigatório e sem depender de rede corporativa liberada para
CDNs. O público não é técnico e a operação é em Windows com PowerShell 5.1 (sem Node/Python garantidos).

## Decisão

Entregar **um único `Dashboards/index.html`** com CSS e JS inline, **sem build, sem bundler, sem
dependência de CDN em runtime**. A única exceção externa de página é a fonte Poppins (com fallback
de stack). A geometria do mundo é embutida como TopoJSON; a estatística e a projeção são escritas à
mão (ver [ADR-002](ADR-002-Projeção-e-Geometria-à-Mão)).

## Consequências

**Positivas**
- Abre com duplo clique; funciona offline; nada quebra por CDN bloqueada.
- Distribuição trivial (um arquivo).
- Superfície de dependência quase nula → menos manutenção.

**Negativas / custos**
- Sem ecossistema npm: tudo é reimplementado (CSV, projeção, estatística, SVG).
- O arquivo é grande (~228 KB, 2640 linhas) e monolítico; navegar exige o
  [mapa de estrutura](Estrutura-do-index-html).
- Sem testes automatizados nem lint — depende do [roteiro manual](Roteiro-de-Testes-Manuais).

## O que quebra se revertida

Introduzir um bundler/CDN violaria a [invariante 2](Invariantes#2-arquivo-único-sem-dependência-de-cdn-em-runtime)
e reintroduziria o atrito que a decisão eliminou.

---

### Veja também
- [Stack e restrições](Stack-e-Restrições)
- [ADR-002 — Projeção e geometria à mão](ADR-002-Projeção-e-Geometria-à-Mão)
- [Invariantes](Invariantes)
