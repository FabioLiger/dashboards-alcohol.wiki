[Início](Home) › Interface e marca › Acessibilidade e contraste

# Acessibilidade e contraste

> A escolha automática de cor de texto por luminância (`textOn`), a armadilha do citron sobre
> branco, os atributos ARIA presentes e o respeito a `prefers-reduced-motion`.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1322–L1326, L45–L61, L563 |
| **Páginas relacionadas** | [Temas claro/escuro](Temas-Claro-e-Escuro) · [Tokens CSS](Tokens-CSS) · [Render dos painéis](Render-dos-Painéis) |

## `textOn` — texto legível sobre fundo dinâmico

`index.html` L1322. Escolhe texto claro ou escuro pela **luminância relativa** (WCAG) do fundo:

```js
function textOn(hex){
  if (!hex || hex[0] !== '#') return '#fff';
  const [r, g, b] = hex2rgb(hex).map(v => { v /= 255;
    return v <= .03928 ? v/12.92 : Math.pow((v + .055)/1.055, 2.4); });
  return (.2126*r + .7152*g + .0722*b) > .38 ? '#12210A' : '#FFFFFF';
}
```

- Lineariza cada canal (curva sRGB) e calcula L = 0,2126·R + 0,7152·G + 0,0722·B.
- Limiar **0,38** → fundos claros recebem texto quase-preto (`#12210A`), escuros recebem branco.

> [!TIP]
> Use `textOn` em **toda célula com fundo dinâmico** (matriz de correlação, chips de continente,
> segmentos de barra). Nunca crave a cor do texto sobre um fundo calculado em runtime — o contraste
> quebra quando o valor muda. Hoje é usado em [`renderCorr`](Referência-de-Funções#rendercorr).

## A armadilha do citron

> [!WARNING]
> **Citron puro (`#B9DA00`) não passa contraste sobre branco.** No tema claro:
> - `--accent` vira **olive `#5F7A00`** — usado só em **texto e borda**;
> - preenchimentos (botões `.primary`, chips, barras) continuam com `--citron`;
> - o wordmark usa `fill="var(--logo)"` (admiral no claro), **não** uma cor cravada.
>
> Ao introduzir um novo elemento verde de texto, use `var(--accent)`, nunca `#B9DA00` direto.

## ARIA e semântica presentes

| Recurso | Onde |
|---|---|
| `lang="pt-BR"` | `<html>` (L2). |
| `role="img"` + `aria-label` no logo | L575. |
| `aria-pressed` nos segmentos/chips | métrica, continente, scatter, mini-segmentos. |
| `aria-label` nos botões-ícone | tema, export, import, zoom, fechar. |
| `role="dialog"`/`aria-modal` | modal de suporte e painel de chat. |
| `role="tooltip"` | `#tip`. |
| `aria-label` no mapa/scatter | SVGs principais. |

## Movimento reduzido

`@media (prefers-reduced-motion:reduce)` (L563) desativa animações. Além disso,
[`countUp`](Referência-de-Funções#countup) checa a media query e escreve o número final direto,
sem contagem.

## Lacunas conhecidas

> [!CAUTION] A confirmar
> Não há verificação automatizada de contraste nem navegação por teclado completa nos gráficos SVG
> (os pontos do scatter e as barras respondem a mouse/pointer, não a foco/Enter). Registrado no
> [backlog](Backlog-de-Melhorias) como melhoria de acessibilidade.

## Checklist rápido ao editar estilo

- [ ] Testei nos **dois temas** (claro e escuro)?
- [ ] Texto sobre fundo dinâmico usa `textOn`?
- [ ] Verde de texto usa `var(--accent)`, não `#B9DA00`?
- [ ] Botão-ícone tem `aria-label`?
- [ ] Animação nova respeita `prefers-reduced-motion`?

---

### Veja também
- [Temas claro/escuro](Temas-Claro-e-Escuro)
- [Tokens CSS](Tokens-CSS)
- [Roteiro de testes manuais](Roteiro-de-Testes-Manuais)
