# Estado da geração

Este é o arquivo de controle de execução do agente de documentação (`Documentacao/_meta/estado.json`).

```json
{
  "versaoEstado": 1,
  "ultimaExecucao": "2026-09-10",
  "modo": "primeira-execucao",
  "projeto": {
    "gitHead": "d1b4f7ab6fa8a62b6f26ba4382de30975187d0b2",
    "gitHeadCurto": "d1b4f7a",
    "gitStatusShort": [
      " M .gitignore",
      " M CLAUDE.md",
      " M Dashboards/index.html",
      "?? .claude/"
    ],
    "observacao": "Working tree tinha alterações não commitadas no momento da geração; a documentação foi baseada no conteúdo em disco de Dashboards/index.html (233482 bytes)."
  },
  "fontes": {
    "Dashboards/index.html": {
      "bytes": 233482,
      "linhas": 2640,
      "sha256": "74cac5d077cf321de912831eae5c7addd1aca404fabf5cf76aa00d1a9388c6bd"
    },
    "Dados/drinks.csv": {
      "bytes": 4384,
      "linhas": 194,
      "sha256": "c65221a9cf9ce0ed50660e56934f482a59a9f73f84335f8a94e9e3dd95d23405"
    },
    ".env.example": {
      "bytes": 468,
      "sha256": "f0db84c61884527327d6e91e05de26e711ab80739ff6f6b8f84f157075607d50"
    },
    "CLAUDE.md": {
      "bytes": 10581,
      "sha256": "88611a218e0dcd3ba70d551127caef77e7bb3ba77dd8bc8f37f87982127b2000"
    },
    "README.md": {
      "bytes": 4519,
      "sha256": "e4e0ed5c4df5cf82e417d5d3add5cd1abd2bb569bf676b34b6d0f4afaafe6865"
    },
    ".gitignore": {
      "bytes": 472,
      "sha256": "3dc1c545534aebdb618ab704c3d5c866a78a82131439c0d6a0a7ba1c2eda5642"
    }
  },
  "paginas": [
    { "arquivo": "README.md", "cobre": ["indice", "navegacao"] },
    { "arquivo": "CHANGELOG.md", "cobre": ["historico-execucoes"] },
    { "arquivo": "01-visao-geral/produto.md", "cobre": ["markup L569-L905", "7 paineis"] },
    { "arquivo": "01-visao-geral/glossario.md", "cobre": ["termos"] },
    { "arquivo": "01-visao-geral/stack-e-restricoes.md", "cobre": ["L1-L9", "invariantes"] },
    { "arquivo": "02-arquitetura/visao-arquitetural.md", "cobre": ["blocos L10,L569,L907,L911"] },
    { "arquivo": "02-arquitetura/fluxo-de-dados.md", "cobre": ["L1412-L1601", "L2632-L2635"] },
    { "arquivo": "02-arquitetura/estado-e-render.md", "cobre": ["L1340-L1351", "L1482-L1601"] },
    { "arquivo": "02-arquitetura/estrutura-do-index-html.md", "cobre": ["arquivo inteiro"] },
    { "arquivo": "03-modulos/parsing-csv.md", "cobre": ["L1126-L1249"] },
    { "arquivo": "03-modulos/geo-ref-e-chaves.md", "cobre": ["L935-L1052"] },
    { "arquivo": "03-modulos/projecao-e-mapa.md", "cobre": ["L1054-L1124", "L1640-L1758"] },
    { "arquivo": "03-modulos/estatistica.md", "cobre": ["L1251-L1310"] },
    { "arquivo": "03-modulos/controles-e-filtros.md", "cobre": ["L1456-L1583", "L2527-L2564"] },
    { "arquivo": "03-modulos/render-paineis.md", "cobre": ["L1588-L2106"] },
    { "arquivo": "03-modulos/env-chaves.md", "cobre": ["L2130-L2160"] },
    { "arquivo": "03-modulos/previsao-do-tempo.md", "cobre": ["L2162-L2233"] },
    { "arquivo": "03-modulos/chat-gemini.md", "cobre": ["L2235-L2493"] },
    { "arquivo": "03-modulos/boot.md", "cobre": ["L2498-L2636"] },
    { "arquivo": "04-referencia/funcoes.md", "cobre": ["L919-L2636"] },
    { "arquivo": "04-referencia/objeto-app.md", "cobre": ["L1340-L1355"] },
    { "arquivo": "04-referencia/tokens-css.md", "cobre": ["L17-L61", "L155-L286", "L552-L566", "L948-L960"] },
    { "arquivo": "05-dados/formato-csv.md", "cobre": ["Dados/drinks.csv", "L1168-L1236"] },
    { "arquivo": "05-dados/regras-de-cabecalho.md", "cobre": ["L1168-L1236"] },
    { "arquivo": "05-dados/conciliacao-de-paises.md", "cobre": ["L935-L1052", "L1216-L1233", "L1120"] },
    { "arquivo": "06-interface-e-marca/layout-e-cards.md", "cobre": ["L80-L405", "L569-L822"] },
    { "arquivo": "06-interface-e-marca/temas-claro-escuro.md", "cobre": ["L17-L61", "L2500-L2507"] },
    { "arquivo": "06-interface-e-marca/acessibilidade-e-contraste.md", "cobre": ["L1322-L1326", "L45-L61", "L563"] },
    { "arquivo": "07-integracoes/gemini.md", "cobre": ["L2329-L2376"] },
    { "arquivo": "07-integracoes/openweather.md", "cobre": ["L2195-L2213", "L2184-L2192"] },
    { "arquivo": "07-integracoes/supabase-suporte.md", "cobre": ["L836-L870", "L2568-L2610"] },
    { "arquivo": "08-operacao/como-rodar.md", "cobre": ["L2149-L2159", "L2632-L2635"] },
    { "arquivo": "08-operacao/troubleshooting.md", "cobre": ["varios"] },
    { "arquivo": "08-operacao/automacoes-e-rotinas.md", "cobre": [".claude/skills", "scheduled-tasks"] },
    { "arquivo": "09-seguranca/chaves-de-api.md", "cobre": ["L2130-L2160", "L2569-L2570", ".gitignore"] },
    { "arquivo": "09-seguranca/tratamento-de-entrada-xss.md", "cobre": ["L2379", "L1204", "L1232", "L2085", "L2385"] },
    { "arquivo": "10-qualidade/invariantes.md", "cobre": ["CLAUDE.md invariantes"] },
    { "arquivo": "10-qualidade/roteiro-de-testes-manuais.md", "cobre": ["checklist"] },
    { "arquivo": "11-decisoes/ADR-001-arquivo-unico-autocontido.md", "cobre": ["arquitetura"] },
    { "arquivo": "11-decisoes/ADR-002-projecao-e-geometria-a-mao.md", "cobre": ["L1054-L1124"] },
    { "arquivo": "11-decisoes/ADR-003-chaves-env-e-fallback.md", "cobre": ["L2130-L2160"] },
    { "arquivo": "11-decisoes/ADR-004-cadeia-de-modelos-gemini.md", "cobre": ["L2238-L2245", "L2329-L2376"] },
    { "arquivo": "11-decisoes/ADR-005-sem-dados-hardcoded.md", "cobre": ["L1216-L1236"] },
    { "arquivo": "12-guias/como-adicionar-filtro.md", "cobre": ["L1482-L1492", "L2248-L2262", "L2402-L2411"] },
    { "arquivo": "12-guias/como-adicionar-metrica.md", "cobre": ["L962-L969", "L1168-L1214"] },
    { "arquivo": "12-guias/contribuindo.md", "cobre": ["CLAUDE.md editando/commits"] },
    { "arquivo": "_meta/backlog-melhorias.md", "cobre": ["backlog"] },
    { "arquivo": "_meta/estado.json", "cobre": ["controle-estado"] }
  ],
  "descobertas": [
    "Recurso de suporte via Supabase (public.suporte) nao esta documentado no CLAUDE.md; documentado a partir do codigo (L2568-L2610).",
    "app/Documentacao ainda nao existe no momento desta execucao."
  ]
}
```
