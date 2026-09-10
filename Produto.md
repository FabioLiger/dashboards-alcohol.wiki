[Início](Home) › Visão geral › Produto

# Produto

> Painel web de inteligência de mercado que transforma uma planilha de consumo de bebidas
> por país em sete painéis analíticos interativos — mapa, KPIs, estatística, correlação,
> dispersão, ranking e perfil por continente — mais chat com IA e previsão do tempo.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) (markup L569–L905), [`README.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/README.md) |
| **Páginas relacionadas** | [Stack e restrições](Stack-e-Restrições) · [Fluxo de dados](Fluxo-de-Dados) · [Render dos painéis](Render-dos-Painéis) |

## O que é

Uma entrega **única e autocontida**: [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html). Todo o
CSS e JavaScript vivem inline. Não há build, bundler, `package.json`, nem dependência de CDN em
tempo de execução — a única requisição externa de página é a fonte Poppins do Google Fonts, com
_fallback_ de stack (`index.html` L9, L71). As integrações opcionais (Gemini, OpenWeatherMap,
Supabase) só disparam quando acionadas pelo usuário ou quando há chave configurada.

O produto é destinado à área de **Inteligência de Mercado da Divisão Nitro** (marca *Deixa Comigo
Bebidas*) e a interface é 100% em **português do Brasil**.

## Para quem

| Público | Uso |
|---|---|
| Analista de mercado | Importa a planilha, filtra por continente/país/faixa e lê os indicadores. |
| Time comercial | Consulta ranking e perfil por continente para priorizar mercados. |
| Manutenção técnica | Edita o `index.html` diretamente (ver [Contribuindo](Contribuindo)). |

## O que o painel oferece

O fluxo é *upload → tudo renderiza*, sem etapas de configuração intermediárias (ver
[invariante 4](Invariantes)). Depois de importar, os sete painéis aparecem:

```mermaid
flowchart TD
    CSV[Planilha CSV solta ou importada] --> DS[buildDataset]
    DS --> APP[(Objeto APP)]
    APP --> K[KPIs agregados]
    APP --> M[Mapa coroplético Equal Earth]
    APP --> E[Estatística descritiva]
    APP --> C[Matriz de correlação de Pearson + η²]
    APP --> D[Dispersão + reta de regressão]
    APP --> R[Ranking Top/Menores 15]
    APP --> T[Perfil por continente]
    APP --> B[Base analítica tabular]
    APP -.contexto.-> IA[Chat Gemini]
```

| Painel | Descrição | Função de render |
|---|---|---|
| **KPIs** | 7 blocos: nº de países, média (destaque), soma, mediana, máx, mín, desvio-padrão/CV. | [`renderKPIs()`](Referência-de-Funções#renderkpis) |
| **Mapa coroplético** | Mapa-múndi em projeção Equal Earth, colorido pela métrica; zoom/pan; clique fixa o país. | [`renderMap()`](Referência-de-Funções#rendermap) |
| **Estatística descritiva** | Tabela por métrica: n, soma, média, mediana, mín, máx, σ, CV. | [`renderStatTable()`](Referência-de-Funções#renderstattable) |
| **Correlação** | Matriz r de Pearson entre tipos de bebida, com significância e η² do continente. | [`renderCorr()`](Referência-de-Funções#rendercorr) |
| **Dispersão** | Scatter país-a-país entre duas métricas + reta de mínimos quadrados e estatísticas. | [`renderScatter()`](Referência-de-Funções#renderscatter) |
| **Ranking** | Top 15 ou Menores 15 na métrica em foco, em barras. | [`renderRank()`](Referência-de-Funções#renderrank) |
| **Perfil por continente** | Média por continente e composição do mix de bebidas (absoluto ou %). | [`renderContinents()`](Referência-de-Funções#rendercontinents) |
| **Base analítica** | Tabela ordenável e filtrável de todos os países da seleção. | [`renderTable()`](Referência-de-Funções#rendertable) |

### Recursos transversais

- **Filtros** — continente (chips), tipo de bebida (métrica em foco), faixa de consumo (slider
  duplo) e países fixados (busca). Ver [Controles e filtros](Controles-e-Filtros).
- **Tema claro/escuro** — botão no cabeçalho; persiste em `localStorage`. Ver [Temas](Temas-Claro-e-Escuro).
- **Exportar seleção** — baixa o recorte atual como CSV. Ver [`exportCSV()`](Referência-de-Funções#exportcsv).
- **Fale com seus DADOS** — chat com Google Gemini que responde sobre o **recorte da tela**. Ver [Chat Gemini](Chat-com-os-Dados-Gemini).
- **Previsão do tempo** — pílula no cabeçalho via geolocalização + OpenWeatherMap. Ver [Previsão do tempo](Previsão-do-Tempo).
- **Suporte** — botão flutuante que envia mensagem para uma tabela Supabase. Ver [Supabase](Integração-Supabase-Suporte).

> [!NOTE]
> **Nenhum dado de consumo é hard-coded.** Todo número vem do CSV importado em runtime. A única
> informação embutida é metadado geográfico (continentes, aliases, malha de fronteiras). É uma das
> [invariantes do projeto](Invariantes#1-nenhum-dado-de-consumo-hard-coded).

## Identidade

Marca Nitro: tipografia **Poppins**, Admiral Blue `#003663`, Citron `#B9DA00`, Chartreuse
`#94C356`. Autor: **Fabio Liger** (rodapé, `index.html` L829). Versão declarada: **1.0**. Detalhes
em [Tokens CSS](Tokens-CSS) e [Temas claro/escuro](Temas-Claro-e-Escuro).

---

### Veja também
- [Stack e restrições](Stack-e-Restrições)
- [Visão arquitetural](Visão-Arquitetural)
- [Glossário](Glossário)
