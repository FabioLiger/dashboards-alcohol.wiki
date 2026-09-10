# Documentação — Painel *Consumo Global de Bebidas Alcoólicas*

> Referência técnica completa do painel web da **Deixa Comigo Bebidas** (Divisão Nitro):
> um único arquivo `Dashboards/index.html` (HTML + CSS + JS inline, ~228 KB), sem build,
> sem dependência de CDN em runtime, 100% em português do Brasil.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Produto documentado** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) (2640 linhas) |
| **Commit de referência** | `d1b4f7a` |
| **Público** | equipe técnica (devs, analistas, manutenção) |

---

## Como ler esta documentação

Esta base é organizada em camadas, do panorama ao detalhe de linha. Sugestão de leitura por perfil:

- **Primeiro contato** → [Visão geral do produto](Produto) → [Stack e restrições](Stack-e-Restrições) → [Como rodar](Como-Rodar).
- **Vai mexer no código** → [Visão arquitetural](Visão-Arquitetural) → [Estrutura do index.html](Estrutura-do-index-html) → [Estado e render](Estado-e-Render) → o módulo relevante em [`03-modulos/`](Parsing-de-CSV).
- **Procurando uma função** → [Referência de funções](Referência-de-Funções) (índice A–Z com assinatura, parâmetros, retorno e chamadores).
- **Investigando um bug** → [Troubleshooting](Troubleshooting) + [Backlog / problemas conhecidos](Backlog-de-Melhorias).

> [!NOTE]
> Toda página traz **trilha de navegação** no topo, um cabeçalho com *Fontes* (arquivo/linha
> verificados) e um bloco **Veja também** no rodapé. As referências de linha apontam para o
> `index.html` do commit acima; confira-as ao editar após mudanças no código.

---

## Mapa de navegação

### 01 · Visão geral
- [Produto](Produto) — o que o painel faz, para quem, os 7 painéis analíticos.
- [Glossário](Glossário) — termos de negócio, estatística e código.
- [Stack e restrições](Stack-e-Restrições) — tecnologias, o que é proibido, por quê.

### 02 · Arquitetura
- [Visão arquitetural](Visão-Arquitetural) — os quatro blocos do arquivo, diagrama geral.
- [Fluxo de dados](Fluxo-de-Dados) — do arquivo solto ao pixel na tela.
- [Estado e render](Estado-e-Render) — o objeto `APP` e o ciclo `renderAll()`.
- [Estrutura do index.html](Estrutura-do-index-html) — mapa de linhas e banners.

### 03 · Módulos
- [Parsing de CSV](Parsing-de-CSV) — `sniffDelim`, `parseCSV`, `num`, `buildDataset`.
- [Referência geográfica e chaves](Referência-Geográfica-e-Chaves) — `key`, `GEO_REF`, `TOPO_ALIAS`.
- [Projeção e mapa](Projeção-e-Mapa) — Equal Earth, decoder TopoJSON, corte no antimeridiano.
- [Estatística](Estatística) — `describe`, `pearson`, `pValue`, `etaSquared`.
- [Controles e filtros](Controles-e-Filtros) — segmentos, chips, faixa, seletor de países.
- [Render dos painéis](Render-dos-Painéis) — KPIs, mapa, correlação, dispersão, ranking, continentes, tabela.
- [Chaves (.env)](Chaves-ENV) — o objeto `ENV`, ordem de carregamento, fallback.
- [Previsão do tempo](Previsão-do-Tempo) — `initWeather`, `fetchWeather`, ícones.
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini) — contexto, cadeia de modelos, UI.
- [Boot](Boot) — a IIFE de inicialização e o cabeamento de eventos.

### 04 · Referência
- [Funções](Referência-de-Funções) — catálogo completo de funções.
- [Objeto `APP`](Objeto-APP) — todos os campos de estado.
- [Tokens CSS](Tokens-CSS) — custom properties, paletas, breakpoints.

### 05 · Dados
- [Formato do CSV](Formato-do-CSV) — colunas, separadores, decimais.
- [Regras de cabeçalho](Regras-de-Cabeçalho) — `HEAD_RULES` e a heurística de fallback.
- [Conciliação de países](Conciliação-de-Países) — como nomes viram chaves e casam com o mapa.

### 06 · Interface e marca
- [Layout e cards](Layout-e-Cards) — grade de 12 colunas, cards, responsividade.
- [Temas claro/escuro](Temas-Claro-e-Escuro) — tokens, persistência, re-render.
- [Acessibilidade e contraste](Acessibilidade-e-Contraste) — `textOn`, armadilha do citron, ARIA.

### 07 · Integrações
- [Gemini](Integração-Gemini) — API REST, prompt, tratamento de erro.
- [OpenWeatherMap](Integração-OpenWeatherMap) — geolocalização, ícones, degradação silenciosa.
- [Supabase (suporte)](Integração-Supabase-Suporte) — formulário de suporte, tabela `public.suporte`.

### 08 · Operação
- [Como rodar](Como-Rodar) — `file://` × HTTP, auto-load.
- [Troubleshooting](Troubleshooting) — sintomas, causas, soluções.
- [Automações e rotinas](Automações-e-Rotinas) — skills e agendamentos do projeto.

### 09 · Segurança
- [Chaves de API](Segurança-Chaves-de-API) — onde vivem, o que nunca fazer.
- [Tratamento de entrada / XSS](Segurança-Tratamento-de-Entrada-XSS) — `esc()`, `innerHTML`, superfície.

### 10 · Qualidade
- [Invariantes](Invariantes) — as 4 regras que não podem quebrar.
- [Roteiro de testes manuais](Roteiro-de-Testes-Manuais) — checklist de regressão.

### 11 · Decisões (ADRs)
- [ADR-001 — Arquivo único autocontido](ADR-001-Arquivo-Único-Autocontido)
- [ADR-002 — Projeção e geometria escritas à mão](ADR-002-Projeção-e-Geometria-à-Mão)
- [ADR-003 — Chaves em `.env` com fallback em `localStorage`](ADR-003-Chaves-em-ENV-com-Fallback)
- [ADR-004 — Cadeia de fallback de modelos Gemini](ADR-004-Cadeia-de-Modelos-Gemini)
- [ADR-005 — Nenhum dado de consumo hard-coded](ADR-005-Sem-Dados-Hard-coded)

### 12 · Guias
- [Como adicionar um filtro](Guia-Como-Adicionar-Filtro)
- [Como adicionar uma métrica](Guia-Como-Adicionar-Métrica)
- [Contribuindo](Contribuindo)

### _meta
- [Estado da geração](Estado-da-Geração) — controle de execução do agente (data, HEAD, hashes).
- [Backlog de melhorias](Backlog-de-Melhorias) — problemas conhecidos e próximas melhorias.
- [CHANGELOG](CHANGELOG) — histórico das execuções deste agente.

---

## Convenções desta base

| Convenção | Significado |
|---|---|
| `index.html` L1234 | Linha 1234 de [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) no commit `d1b4f7a`. |
| `> [!CAUTION] A confirmar` | Ponto que não pôde ser 100% verificado no código nesta execução. |
| Alerta `> [!WARNING]` | Armadilha real, capaz de causar regressão. |
| Link relativo | Toda referência entre páginas usa caminho relativo com âncora. |

> [!IMPORTANT]
> Fontes de verdade do projeto: [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) e [`README.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/README.md).
> Esta documentação **descreve** o código; nunca o substitui nem o altera. Bug encontrado é
> registrado no [backlog](Backlog-de-Melhorias), nunca corrigido aqui.

---

### Veja também
- [Visão geral do produto](Produto)
- [Visão arquitetural](Visão-Arquitetural)
- [Referência de funções](Referência-de-Funções)
