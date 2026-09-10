[Início](Home) › Qualidade › Invariantes

# Invariantes

> As regras que não podem quebrar. Vêm de [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) e do próprio código.
> Qualquer alteração precisa preservá-las; testes manuais existem para verificá-las.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) (seção *Invariantes*); [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) |
| **Páginas relacionadas** | [Stack e restrições](Stack-e-Restrições) · [Roteiro de testes manuais](Roteiro-de-Testes-Manuais) · [Decisões (ADRs)](ADR-001-Arquivo-Único-Autocontido) |

## 1. Nenhum dado de consumo hard-coded

Todo número vem do CSV importado em runtime. A **única** exceção é metadado **geográfico**:
continentes, aliases de nomes de país ([`GEO_REF`](Referência-Geográfica-e-Chaves)) e a malha de
fronteiras (`WORLD_TOPO`). Se embutir um valor de consumo "para testar", remova antes de salvar.

- **O que quebra se violar:** o painel passa a mentir; perde a premissa de "seus dados, sua análise".
- **Onde verificar:** [`buildDataset`](Referência-de-Funções#builddataset) só lê números de `r[cols[m]]`.
- Ver [ADR-005](ADR-005-Sem-Dados-Hard-coded).

## 2. Arquivo único, sem dependência de CDN em runtime

Nada de d3, bundler ou `fetch()` de código. A fonte Google é o único recurso externo de página, com
fallback de stack. As integrações (Gemini/OpenWeather/Supabase) são chamadas de **dados**, sob
demanda — não dependências de runtime do núcleo.

- **O que quebra se violar:** o painel deixa de funcionar offline / em rede restrita.
- **Onde verificar:** só `<link>` de fonte no `<head>` (L7–L9); todo o resto é inline.
- Ver [ADR-001](ADR-001-Arquivo-Único-Autocontido).

## 3. Nenhuma chave de API secreta no código

`GEMINI_API_KEY` e `OPENWEATHER_API_KEY` vivem no `.env` (git-ignorado), lidos por
[`ENV.load()`](Chaves-ENV). Não crie `config.js`.

- **Exceção explícita:** a **publishable key** do Supabase no código (L2570), segura por RLS. Não é
  segredo. Ver [Chaves de API](Segurança-Chaves-de-API) e [Supabase](Integração-Supabase-Suporte).
- **O que quebra se violar:** vazamento de segredo no histórico git.
- Ver [ADR-003](ADR-003-Chaves-em-ENV-com-Fallback).

## 4. Mínimo de cliques até o dado aparecer

Importou → tudo renderiza. Não acrescente etapas de configuração entre o upload e o resultado.

- **O que quebra se violar:** atrito; contraria o design "solte a planilha e o painel se monta".
- **Onde verificar:** [`loadText`](Referência-de-Funções#loadtext) mostra o board e chama `renderAll`
  no mesmo fluxo do import.

## Invariantes técnicas adicionais (do código)

| Invariante | Motivo | Onde |
|---|---|---|
| **Corte no antimeridiano** em `buildPaths` | senão Rússia/Fiji desenham faixa horizontal | [Projeção e mapa](Projeção-e-Mapa#corte-no-antimeridiano) |
| **País sem match some do mapa, nunca das estatísticas** | integridade analítica | [Conciliação de países](Conciliação-de-Países) |
| **`key()` é a única ponte de nomes** | consistência CSV↔geo↔mapa | [Geo-ref e chaves](Referência-Geográfica-e-Chaves) |
| **Muta `APP` → `renderAll()`** (sem render incremental) | coerência entre painéis | [Estado e render](Estado-e-Render) |
| **Filtro novo reflete em `filterSummary` + `chatSyncCtx`** | o chat não pode mentir sobre a tela | [Como adicionar filtro](Guia-Como-Adicionar-Filtro) |
| **σ amostral (n−1)** consistente | KPIs, tabela e chat batem | [Estatística](Estatística) |
| **Dado do usuário via `innerHTML` passa por `esc()`** | XSS armazenado | [XSS](Segurança-Tratamento-de-Entrada-XSS) |
| **Encoding UTF-8 sem BOM; regex de diacríticos via `new RegExp`** | acentos e `sed`/`perl` | [Contribuindo](Contribuindo) |

> [!IMPORTANT]
> Estas invariantes são a base do [roteiro de testes manuais](Roteiro-de-Testes-Manuais). Antes
> de considerar qualquer mudança pronta, percorra o roteiro nos **dois temas**.

---

### Veja também
- [Roteiro de testes manuais](Roteiro-de-Testes-Manuais)
- [Stack e restrições](Stack-e-Restrições)
- [Decisões (ADRs)](ADR-001-Arquivo-Único-Autocontido)
