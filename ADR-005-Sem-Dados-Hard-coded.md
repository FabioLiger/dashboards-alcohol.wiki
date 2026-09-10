[Início](Home) › Decisões › ADR-005

# ADR-005 — Nenhum dado de consumo hard-coded

> Status: **aceita e em vigor**. É a invariante 1 do projeto.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md); [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1216–L1236 |
| **Páginas relacionadas** | [Invariantes](Invariantes) · [Conciliação de países](Conciliação-de-Países) · [Produto](Produto) |

## Contexto

O painel é uma ferramenta de análise: o valor está em ler **os dados do usuário**, não números
fixos. Embutir valores de consumo "para demonstrar" corromperia a premissa e poderia enganar quem
lê os indicadores.

## Decisão

**Todo número de consumo vem do CSV importado em runtime.** A única informação embutida é metadado
**geográfico**:
- listas de continentes e nomes de país canônicos ([`GEO_REF`](Referência-Geográfica-e-Chaves));
- aliases PT/EN e `TOPO_ALIAS`;
- a malha de fronteiras (`WORLD_TOPO`).

Países sem correspondência geográfica **permanecem nas estatísticas** e só somem do mapa — nunca
são descartados (ver [Conciliação de países](Conciliação-de-Países)).

## Consequências

**Positivas**
- O painel nunca "mente"; a análise é sempre sobre os dados carregados.
- Reutilizável com qualquer planilha no formato esperado (ou via heurística de colunas).

**Negativas / custos**
- Abre **vazio** — exige o passo de importar (mitigado pelo auto-load sob HTTP e pelo drag & drop).
- Metadado geográfico precisa de manutenção quando surgem países/grafias novos.

## Verificação

> [!IMPORTANT]
> Ao testar com valores fixos, **remova-os antes de salvar**. A revisão de código e o
> [roteiro manual](Roteiro-de-Testes-Manuais) devem confirmar que nenhum número de
> consumo está embutido — só metadado geográfico.

---

### Veja também
- [Invariantes](Invariantes)
- [Conciliação de países](Conciliação-de-Países)
- [Produto](Produto)
