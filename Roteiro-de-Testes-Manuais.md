[Início](Home) › Qualidade › Roteiro de testes manuais

# Roteiro de testes manuais

> Não há testes automatizados. Este checklist cobre importação, filtros, cada painel, integrações e
> as invariantes — a ser percorrido nos **dois temas** antes de dar uma mudança por pronta.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html); [`Dados/drinks.csv`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dados/drinks.csv) |
| **Páginas relacionadas** | [Invariantes](Invariantes) · [Como rodar](Como-Rodar) · [Troubleshooting](Troubleshooting) |

## Preparação

- [ ] Abrir o painel (`file://` e, para auto-load/`.env`, via HTTP — ver [Como rodar](Como-Rodar)).
- [ ] Ter `Dados/drinks.csv` à mão e, opcionalmente, uma planilha com cabeçalhos em inglês e outra
  com separador `;` e decimal `,`.

## Importação

- [ ] Arrastar o CSV monta o painel; o empty state some.
- [ ] Botão **Importar planilha** abre o seletor e importa.
- [ ] CSV com cabeçalho EN e com `;`/`,` decimal importam corretamente.
- [ ] CSV sem cabeçalho reconhecível → banner `#warn` explica o mapeamento por heurística.
- [ ] País duplicado entra só uma vez; país fora da base aparece no aviso "sem correspondência".
- [ ] Números com milhar (`1.234` / `1,234`) e decimal são lidos certo (ver [`num`](Parsing-de-CSV#num--número-tolerante)).

## Filtros

- [ ] Chips de continente filtram (toggle); "limpar filtros" reseta.
- [ ] Segmento de métrica troca o foco e **reseta a faixa** de consumo.
- [ ] Slider duplo respeita `lo>hi` (troca) e mostra selo `completa`/`ativa`.
- [ ] Busca de país fixa/desfixa; tags removíveis funcionam.
- [ ] Fixar país por clique no **mapa**, **scatter**, **ranking** e **tabela**.

## Painéis

- [ ] **KPIs** animam (count-up) e mostram país líder/empates em Máx/Mín.
- [ ] **Mapa**: zoom (roda), pan (arraste), reenquadrar; alternar Quantis/Linear muda as classes.
- [ ] **Mapa**: Rússia e Fiji **não** desenham faixa horizontal ([antimeridiano](Projeção-e-Mapa#corte-no-antimeridiano)).
- [ ] **Estatística**: valores coerentes com os KPIs (mesma métrica).
- [ ] **Correlação**: cores, significância e η² aparecem; `title` com r/n/p.
- [ ] **Dispersão**: reta animada; caixa com r, R², n, p, equação; troca de eixos funciona.
- [ ] **Ranking**: alternar Maiores/Menores; barras animam.
- [ ] **Continentes**: alternar Média absoluta/Mix %; tooltip por segmento.
- [ ] **Tabela**: ordenar por cada coluna; busca local; clique fixa país.
- [ ] **Exportar seleção** baixa CSV coerente com os filtros.

## Integrações

- [ ] **Chat**: abrir, sugestões, enviar pergunta; resposta cita a seleção atual e mostra o modelo.
- [ ] **Chat**: mudar um filtro muda a linha de contexto (`#chatCtx`) e a próxima resposta.
- [ ] **Chat** sob `file://` sem `.env`: pede a chave uma vez e guarda.
- [ ] **Clima**: com chave + geolocalização concedida, a pílula aparece; negada, some sem erro.
- [ ] **Suporte**: modal abre/fecha (X, cancelar, Escape, clique fora); envio dá toast.

## Temas e acessibilidade

- [ ] Alternar tema **re-renderiza** (cores de correlação/mapa reconciliam).
- [ ] Tema salvo é aplicado ao recarregar (sem flash).
- [ ] Contraste OK no tema **claro** (texto verde é olive, não citron puro).
- [ ] `prefers-reduced-motion` desativa animações e o count-up.

## Responsividade

- [ ] ≤1280px: cards em largura total, KPIs 4 colunas.
- [ ] ≤980px: pílula de clima some.
- [ ] ≤760px: KPIs 2 colunas, filtros largura total.
- [ ] Nenhum scroll horizontal do `body` (conteúdo largo rola dentro do container).

> [!TIP]
> Ao investigar uma regressão, comece pelo banner `#warn` e pelo console. A tabela sintoma→causa
> está em [Troubleshooting](Troubleshooting).

---

### Veja também
- [Invariantes](Invariantes)
- [Troubleshooting](Troubleshooting)
- [Acessibilidade e contraste](Acessibilidade-e-Contraste)
