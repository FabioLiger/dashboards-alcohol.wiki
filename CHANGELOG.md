# CHANGELOG — Documentação do SITE

> Histórico das execuções do agente `documentacao-site` (mais recente no topo). Cada entrada:
> data, modo, páginas criadas/alteradas e o que melhorou.

## 2026-09-10 — Primeira execução (criação da estrutura completa)

**Modo:** primeira execução (não existia `Documentacao/`).
**Commit de referência do projeto:** `d1b4f7a`.

### Páginas criadas (38 + índice)

- **Raiz:** `README.md` (índice/mapa), `CHANGELOG.md`.
- **01-visao-geral:** `produto.md`, `glossario.md`, `stack-e-restricoes.md`.
- **02-arquitetura:** `visao-arquitetural.md`, `fluxo-de-dados.md`, `estado-e-render.md`, `estrutura-do-index-html.md`.
- **03-modulos:** `parsing-csv.md`, `geo-ref-e-chaves.md`, `projecao-e-mapa.md`, `estatistica.md`, `controles-e-filtros.md`, `render-paineis.md`, `env-chaves.md`, `previsao-do-tempo.md`, `chat-gemini.md`, `boot.md`.
- **04-referencia:** `funcoes.md`, `objeto-app.md`, `tokens-css.md`.
- **05-dados:** `formato-csv.md`, `regras-de-cabecalho.md`, `conciliacao-de-paises.md`.
- **06-interface-e-marca:** `layout-e-cards.md`, `temas-claro-escuro.md`, `acessibilidade-e-contraste.md`.
- **07-integracoes:** `gemini.md`, `openweather.md`, `supabase-suporte.md`.
- **08-operacao:** `como-rodar.md`, `troubleshooting.md`, `automacoes-e-rotinas.md`.
- **09-seguranca:** `chaves-de-api.md`, `tratamento-de-entrada-xss.md`.
- **10-qualidade:** `invariantes.md`, `roteiro-de-testes-manuais.md`.
- **11-decisoes:** `ADR-001` … `ADR-005`.
- **12-guias:** `como-adicionar-filtro.md`, `como-adicionar-metrica.md`, `contribuindo.md`.
- **_meta:** `estado.json`, `backlog-melhorias.md`.

### Destaques

- Mapeamento linha-a-linha do `index.html` (2640 linhas) e catálogo completo de funções com
  assinatura, retorno e chamadores.
- Algoritmos explicados passo a passo: `key()`, decoder TopoJSON, corte no antimeridiano, projeção
  Equal Earth, z de Fisher, η².
- **Descoberto e documentado** o recurso de **suporte via Supabase** (`public.suporte`,
  publishable key + RLS), ausente do `CLAUDE.md`.
- 5 ADRs reconstruídos a partir de decisões implícitas no código.
- Diagramas Mermaid (flowchart, sequence, state) em arquitetura, fluxo de dados, módulos e integrações.
- Alertas GitHub (`NOTE`/`TIP`/`WARNING`/`IMPORTANT`/`CAUTION`) para armadilhas e pontos a confirmar.

### Pontos marcados "A confirmar"

- RLS efetiva de `public.suporte`; geolocalização sob `file://`; existência futura da documentação
  do app Android para cross-link. Registrados em [`Backlog-de-Melhorias`](Backlog-de-Melhorias).
