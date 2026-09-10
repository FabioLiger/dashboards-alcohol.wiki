[Início](Home) › Visão geral › Stack e restrições

# Stack e restrições

> O painel é HTML/CSS/JS puro em um único arquivo, deliberadamente sem dependências de runtime.
> Esta página lista o que é usado, o que é proibido e por quê.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1–L9, L907–L910; [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) |
| **Páginas relacionadas** | [Invariantes](Invariantes) · [Visão arquitetural](Visão-Arquitetural) · [ADR-001](ADR-001-Arquivo-Único-Autocontido) |

## Tecnologias empregadas

| Camada | Tecnologia | Observação |
|---|---|---|
| Estrutura | HTML5 semântico | `<html lang="pt-BR">` (`index.html` L2). |
| Estilo | CSS puro com custom properties | Tema por `data-theme`; ver [Tokens CSS](Tokens-CSS). |
| Lógica | JavaScript ES2015+ (`'use strict'`) | Sem transpilação; roda direto no navegador. |
| Gráficos | **SVG construído à mão** | Mapa, scatter, ranking, continentes — nada de `<canvas>` nem d3. |
| Números | `Intl.NumberFormat('pt-BR')` | Formatação `nfInt`/`nf1`/`nf2` (`index.html` L926–L932). |
| Fonte | Poppins (Google Fonts) | Único recurso externo de página, com stack de fallback. |
| Geometria | Natural Earth 110m (TopoJSON, world-atlas) | Embutida em `<script id="world-geometry">` (L907). |

### Integrações externas (opcionais, sob demanda)

| Serviço | Quando dispara | Página |
|---|---|---|
| Google Gemini (REST `v1beta`) | Usuário abre o chat e envia pergunta. | [Gemini](Integração-Gemini) |
| OpenWeatherMap | Há `OPENWEATHER_API_KEY` **e** geolocalização concedida. | [OpenWeather](Integração-OpenWeatherMap) |
| Supabase (REST) | Usuário envia o formulário de suporte. | [Supabase](Integração-Supabase-Suporte) |

> [!NOTE]
> Nenhuma dessas integrações é necessária para o núcleo analítico funcionar. Sem chaves e sem
> rede, o painel importa a planilha e renderiza todos os sete painéis normalmente.

## Restrições (invariantes)

Estas regras vêm de [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) e estão detalhadas em
[Invariantes](Invariantes). Resumo:

1. **Nenhum dado de consumo hard-coded** — só metadado geográfico pode ser embutido.
2. **Arquivo único, sem CDN em runtime** — nada de d3, bundler ou `fetch()` de código.
3. **Nenhuma chave de API no código** — vivem no `.env` (git-ignorado); ver [Chaves de API](Segurança-Chaves-de-API).
4. **Mínimo de cliques até o dado** — importou, renderiza; sem etapas intermediárias.

> [!WARNING]
> Há **uma exceção histórica** à regra 3: as credenciais **publicáveis** do Supabase estão no
> código (`index.html` L2569–L2570). São *publishable keys* por design, protegidas por RLS que só
> permite INSERT — não confundir com as chaves secretas do Gemini/OpenWeather. Ver
> [Chaves de API](Segurança-Chaves-de-API) e [Supabase](Integração-Supabase-Suporte).

## Ambiente de desenvolvimento

- **Sistema garantido:** Windows com **PowerShell 5.1**. Python e Node **não** são garantidos.
- **Sem build/lint/testes automatizados** — o arquivo é a fonte da verdade, editado diretamente.
- **Encoding:** UTF-8 **sem BOM**, cheio de acentos. `sed`/`perl` neste ambiente comem barras
  invertidas em literais de regex (por isso `key()` e `buildDataset()` usam `new RegExp('[\\u0300-\\u036f]','g')`
  em vez de `/[̀-ͯ]/g`). Ver [Contribuindo](Contribuindo).

## Por que essas escolhas

O racional completo está nos ADRs:
[ADR-001 (arquivo único)](ADR-001-Arquivo-Único-Autocontido),
[ADR-002 (geometria à mão)](ADR-002-Projeção-e-Geometria-à-Mão),
[ADR-005 (sem dados hard-coded)](ADR-005-Sem-Dados-Hard-coded).

---

### Veja também
- [Invariantes](Invariantes)
- [Como rodar](Como-Rodar)
- [Estrutura do index.html](Estrutura-do-index-html)
