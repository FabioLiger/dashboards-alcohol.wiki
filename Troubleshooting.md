[Início](Home) › Operação › Troubleshooting

# Troubleshooting

> Sintomas comuns, causa provável e onde olhar no código. A maioria das "falhas" é degradação
> silenciosa por design — o banner `#warn` e o console são os primeiros lugares a checar.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) (vários) |
| **Páginas relacionadas** | [Como rodar](Como-Rodar) · [Parsing de CSV](Parsing-de-CSV) · [Conciliação de países](Conciliação-de-Países) |

## Importação

| Sintoma | Causa provável | Onde olhar |
|---|---|---|
| "Não consegui ler o arquivo" (toast) | menos de 2 linhas, ou sem coluna de país/numérica | [`buildDataset`](Referência-de-Funções#builddataset) L1180, L1202, L1209 |
| Coluna errada virou métrica | cabeçalho não reconhecido → heurística | banner `#warn`; [Regras de cabeçalho](Regras-de-Cabeçalho) |
| País sumiu da tabela | nome duplicado (só a 1ª entra) | `seen` Set, L1216 |
| Números "estranhos" (milhar/decimal) | formato PT/EN ambíguo | [`num`](Parsing-de-CSV#num--número-tolerante) L1156 |

## Mapa

| Sintoma | Causa provável | Onde olhar |
|---|---|---|
| País cinza apesar de ter dado | `canonK` não casa com a malha | [Conciliação de países](Conciliação-de-Países); `alias`/`TOPO_ALIAS` |
| Faixa horizontal atravessando o mapa | corte no antimeridiano removido/quebrado | [`buildPaths`](Projeção-e-Mapa#corte-no-antimeridiano) L1104 |
| Mapa não aparece | `WORLD_TOPO` ausente/corrompido | `<script id="world-geometry">` L907 |
| Zoom "preso" | `view.k` fora de [1,9] | [`wireMapInteractions`](Referência-de-Funções#wiremapinteractions) L1709 |

> [!NOTE]
> **Bbox largo de Rússia/Fiji é legítimo**, não é bug — essas geometrias cruzam o antimeridiano. O
> bug seria a faixa horizontal, que o corte previne.

## Chat (Gemini)

| Sintoma | Causa provável | Ação |
|---|---|---|
| "A chave do Gemini foi recusada" | 401/403 — chave inválida | corrigir `GEMINI_API_KEY` no `.env` |
| "Todos os modelos falharam" | 429/404/5xx em toda a cadeia | esperar cota, revisar `GEMINI_MODELS` |
| Pede a chave via prompt | rodando sob `file://` sem `.env` | servir por HTTP (ver [Como rodar](Como-Rodar)) |
| Resposta ignora um filtro novo | filtro não refletido no contexto | atualizar `filterSummary` e `chatSyncCtx` — ver [guia](Guia-Como-Adicionar-Filtro) |

## Previsão do tempo

| Sintoma | Causa provável |
|---|---|
| Pílula não aparece | sem `OPENWEATHER_API_KEY`, geolocalização negada, timeout ou erro de rede |
| Pílula some em telas estreitas | `@media (max-width:980px)` oculta `.weather` (por design) |

Tudo isso é **degradação silenciosa** — nunca há erro visível. Ver
[OpenWeather](Integração-OpenWeatherMap).

## Suporte (Supabase)

| Sintoma | Causa provável |
|---|---|
| "Não foi possível enviar agora" | erro de rede/HTTP no POST; ver `console.error` |
| Nada acontece ao Enviar | campos obrigatórios vazios (validação HTML) |

Ver [Supabase](Integração-Supabase-Suporte).

## Ferramentas de diagnóstico

- **Banner `#warn`** — o primeiro lugar após importar; explica mapeamentos de coluna e países sem match.
- **Console do navegador** — erros de suporte e exceções de rede.
- **Alternar tema** — reproduz regressões de contraste.
- **`renderAll()` no console** — força um re-render após mexer em `APP` manualmente.

> [!IMPORTANT]
> Bug confirmado no código é registrado no [backlog](Backlog-de-Melhorias) e nunca
> corrigido pela documentação. As correções seguem o fluxo normal do projeto (issues/PRs e a skill
> de commit) — ver [Automações e rotinas](Automações-e-Rotinas).

---

### Veja também
- [Como rodar](Como-Rodar)
- [Regras de cabeçalho](Regras-de-Cabeçalho)
- [Backlog de melhorias](Backlog-de-Melhorias)
