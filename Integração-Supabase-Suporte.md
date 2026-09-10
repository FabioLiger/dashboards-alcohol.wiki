[Início](Home) › Integrações › Supabase (suporte)

# Integração — Supabase (formulário de suporte)

> O botão flutuante de suporte abre um modal que grava `{nome, email, mensagem}` na tabela
> `public.suporte` de um projeto Supabase, via REST, com uma chave **publicável** protegida por RLS
> que só permite INSERT.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L836–L870 (markup), L2568–L2610 (boot) |
| **Páginas relacionadas** | [Boot](Boot) · [Chaves de API](Segurança-Chaves-de-API) · [Layout e cards](Layout-e-Cards) |

> [!NOTE]
> Este recurso **não** está descrito no [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) (que lista chat e clima como
> as integrações). Foi documentado a partir da leitura direta do código nesta execução.

## Endpoint

```
POST {SUPABASE_URL}/rest/v1/suporte
  apikey: {SUPABASE_KEY}
  Content-Type: application/json
  Prefer: return=minimal
  body: { "nome": "...", "email": "...", "mensagem": "..." }
```

Valores no código (L2569–L2570): `SUPABASE_URL = https://jedqlueannununydpabl.supabase.co`,
`SUPABASE_KEY = sb_publishable_…` (chave **publicável**).

## Por que a chave no código é aceitável

> [!IMPORTANT]
> A `SUPABASE_KEY` é uma **publishable key**, projetada para viver no cliente. A segurança vem da
> **RLS (Row Level Security)** da tabela `public.suporte`, que — conforme o comentário no código
> (L2568) — só permite **INSERT**. Isso **não** contradiz a [invariante](Invariantes)
> "nenhuma chave no código": a invariante trata de **segredos** (Gemini, OpenWeather). Chaves
> publicáveis do Supabase são a exceção explícita. Ver [Chaves de API](Segurança-Chaves-de-API).

## Fluxo da UI

```mermaid
sequenceDiagram
    actor U as Usuário
    participant Modal
    participant SB as Supabase REST
    U->>Modal: clica #btnSupport
    Modal->>Modal: abre #supportOverlay, foca #supName
    U->>Modal: preenche nome/email/mensagem, Enviar
    Modal->>SB: POST /rest/v1/suporte
    alt 2xx
        SB-->>Modal: ok → toast + fecha
    else erro
        SB-->>Modal: console.error + toast neutro
    end
```

- Abertura/fecho: `#btnSupport`, `#supportClose`, `#supportCancel`, clique fora e tecla `Escape`
  (L2577–L2581).
- `submit` (L2582): monta o payload, desabilita o botão, faz o `POST`, trata erro e reabilita no
  `finally`.
- Campos obrigatórios (`required`) e tipos `email` no HTML garantem validação básica antes do envio.

## Comportamento em falha

Erro de rede/HTTP → `console.error('Falha ao enviar suporte:', err)` e toast neutro *"Não foi
possível enviar agora."*. O modal permanece aberto para nova tentativa.

## Considerações

- **Envio de dados pessoais:** o usuário informa nome e e-mail conscientemente, para receber
  resposta. É uma ação explícita (clicar Enviar).
- **Sem confirmação de entrega no cliente** além do status HTTP (usa `Prefer: return=minimal`).

> [!CAUTION] A confirmar
> A política de RLS efetiva da tabela `public.suporte` (só INSERT, sem SELECT/UPDATE/DELETE para a
> chave publicável) é afirmada por comentário no código, mas não pôde ser verificada no painel do
> Supabase nesta execução. Registrado no [backlog](Backlog-de-Melhorias) para validação.

---

### Veja também
- [Boot](Boot)
- [Chaves de API](Segurança-Chaves-de-API)
- [Invariantes](Invariantes)
