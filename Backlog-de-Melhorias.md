# Backlog de melhorias da documentação

> Fila priorizada para as próximas execuções do agente `documentacao-site`. Em modo APRIMORAMENTO,
> ao menos 5 itens daqui devem ser executados por rodada; em ATUALIZAÇÃO, o que sobrar de fôlego.
> Mantenha **≥ 10 itens** para a próxima execução.

Última revisão: 2026-09-10 · Modo: primeira execução (estrutura completa criada).

## Problemas conhecidos do produto (registrados, não corrigidos aqui)

> Bug encontrado é registrado, nunca corrigido pela documentação. Estes precisam de verificação/decisão no código.

- **[código] RLS da tabela `public.suporte` não verificada.** O código afirma (comentário) que a
  RLS só permite INSERT; confirmar no painel do Supabase. Ref.: [Supabase](Integração-Supabase-Suporte).
- **[código] Geolocalização sob `file://`.** Confirmar em quais navegadores a pílula de clima
  funciona/quebra sob `file://`. Ref.: [OpenWeather](Integração-OpenWeatherMap).
- **[código] Acessibilidade dos gráficos SVG.** Pontos do scatter e barras respondem a
  mouse/pointer, não a teclado/foco. Avaliar navegação por teclado. Ref.: [Acessibilidade](Acessibilidade-e-Contraste).
- **[código] Continente sem `esc()` na tabela.** Hoje seguro (lista fechada), mas frágil se aceitar
  continente livre do CSV. Ref.: [XSS](Segurança-Tratamento-de-Entrada-XSS).
- **[código] Duplicação da precisão decimal adaptativa** (`d.max < 30 ? 2 : …`) repetida em vários
  renderizadores — candidato a helper. Ref.: [Render dos painéis](Render-dos-Painéis).

## Melhorias de documentação (priorizadas)

1. **Auditar todos os pontos de `innerHTML`** e listar, na página de XSS, cada um com "escapado?
   sim/não" e a justificativa. (alto valor de segurança)
2. **Diagrama do decoder TopoJSON** passo a passo (arcos delta → anel → path projetado), com um
   exemplo numérico pequeno. Enriquecer [Projeção e mapa](Projeção-e-Mapa).
3. **Tabela completa de aliases** (`GEO_REF.alias` + `TOPO_ALIAS`) numa página anexa de
   [Conciliação de países](Conciliação-de-Países), para consulta rápida.
4. **Exemplos comentados de CSV problemáticos** (separador `;`, decimal `,`, cabeçalho EN, sem
   cabeçalho) com o aviso resultante — em [Regras de cabeçalho](Regras-de-Cabeçalho).
5. **Página de performance**: custo de `buildPaths` (build único), re-render total, debounce da
   faixa, animações; medir com ~200 países.
6. **Cross-link com a documentação do app Android** assim que `../../app/Documentacao/README.md`
   existir; marcar paridade de comportamento (parsing, `key`, estatística).
7. **Glossário visual do mapa**: legenda, classes por quantis × linear, estados `hit/dim/on`,
   ilustrados.
8. **Verificação automatizada de links** da pasta (script utilitário documentado) para as próximas
   execuções não dependerem só de inspeção manual.
9. **Exemplos de prompts do chat** e respostas esperadas (sem chamar a API), demonstrando o
   respeito aos filtros — em [Chat Gemini](Chat-com-os-Dados-Gemini).
10. **ADR-006 — Formulário de suporte via Supabase**: registrar a decisão (publishable key + RLS)
    como ADR próprio, além da página de integração.
11. **Página de "estados da UI"** (vazio, importado, erro, sem seleção) com capturas ou descrições
    detalhadas por painel.
12. **Detalhar `renderScatter`** com a matemática da reta animada (dash-offset) e o cálculo dos
    ticks — aprofundar [Render dos painéis](Render-dos-Painéis).
13. **Tabela de eventos → função** (qual listener chama o quê) como referência de interação.
14. **Revisão de redação** para uniformizar voz e reduzir repetição entre módulos e referência.

## Concluído nesta execução

- Estrutura completa criada (01 a 12 + _meta).
- Documentado o recurso **Supabase de suporte** (ausente no `CLAUDE.md`).
- ADRs 001–005.
- Diagramas Mermaid em visão geral, arquitetura, fluxo, módulos e integrações.
