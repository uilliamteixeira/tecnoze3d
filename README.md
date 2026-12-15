# Tecnoze OS

**Plataforma de automação, inteligência de mercado e operação para e-commerce.**

A Tecnoze 3D é uma operação enxuta em Salvador-BA com três impressoras (1 Bambu Lab A1 Combo e 2 A1 Mini). O **Tecnoze OS** centraliza a pesquisa de demanda orgânica, leitura de relatórios do Seller Center, cálculo real de custo por placa/máquina, geração assistida de anúncios e acompanhamento de pedidos via API.

> Este repositório é a vitrine técnica do projeto (arquitetura, fluxos e decisões). O código-fonte de produção e os dados da operação permanecem em repositório privado.

---

## O painel em produção

*(Nas capturas, dados de compradores e valores financeiros sensíveis estão ocultos.)*

### 1. Sincronização de pedidos e catálogo (Shopee Open API)
Leitura contínua de pedidos dos últimos 30 dias, status de envio, prazos e catálogo ativo integrado à Shopee Open API.

![Painel de Pedidos 30d](docs/img/06_pedidos_30d.png)

### 2. Radar de Oportunidades (Mineração + Viabilidade)
Cruzamento de buscas orgânicas (Google Suggest BR + Autocomplete Shopee), seleção automática de máquina (priorizando A1 Mini 0.6 para giro/lote), estimativa de custo unitário e margem líquida antes de colocar o item em produção.

![Radar de Oportunidades](docs/img/07_radar_oportunidades.png)

### 3. Leitura de relatórios `.xlsx` e gargalos
Importação múltipla de planilhas do Seller Center com análise automatizada por IA para detectar oportunidades de lote/preço e alertas de gargalo (conversão zerada, rejeição alta e faixas de taxa desfavoráveis).

![Prints e Relatórios Seller](docs/img/08_relatorios_seller.png)

---

## Arquitetura

```mermaid
flowchart LR
    subgraph Externo["APIs e Fontes Externas"]
        API["Shopee Open API v2"]
        GS["Google Suggest BR"]
        SC["Seller Center (.xlsx / prints)"]
        DR["Google Drive (fotos reais)"]
    end

    subgraph Orquestracao["Automação e Workers"]
        N8N["n8n (Workflows e Webhooks)"]
        SCR["Scripts Python e Node.js"]
        DK["Docker / VPS"]
    end

    subgraph App["Aplicação e Dados"]
        NEXT["Painel Next.js + API Routes (Vercel)"]
        AUTH["Middleware Auth + Sessão HttpOnly"]
        DB["Supabase (PostgreSQL + RLS)"]
    end

    subgraph IA["Camada de IA (LLMs)"]
        GEM["Gemini (visão e texto)"]
        CLD["Claude (contingência)"]
    end

    API <--> SCR
    API <--> N8N
    GS --> NEXT
    SC --> NEXT
    DR --> NEXT
    N8N <--> DB
    SCR <--> DB
    NEXT --> AUTH --> DB
    NEXT --> GEM
    N8N --> GEM
    GEM -. fallback .-> CLD
```

---

## Confiabilidade, logs e sustentação dos fluxos

Como a operação depende de integrações externas e chamadas a LLMs em produção, a arquitetura foi desenhada com foco em previsibilidade e rastreabilidade:

- **Validação estrita de saída (IA sem alucinação):** os modelos geram títulos, descrições e análises, mas peso, medidas, material e regras fiscais vêm da ficha técnica. Uma camada de validação bloqueia textos que inventem números fora do cadastro, citem termos proibidos ou marcas de terceiros.
- **Tratamento de falhas de integração:** renovação automática de tokens OAuth da Shopee Open API, controle de deduplicação contra o catálogo existente e tratamento de timeouts, *rate limit* e respostas JSON fora do padrão.
- **Logs e auditoria de decisões:** cada descarte do radar de demanda ou alerta de gargalo registra o motivo explícito no banco, facilitando o diagnóstico de causa raiz sem "caixa-preta".
- **Segurança e isolamento:** autenticação no backend via middleware com sessão `HttpOnly`, Row Level Security (RLS) no Supabase, trava pré-commit contra vazamento de chaves/segredos e backups cifrados em repositório privado.

---

## Decisões de negócio automatizadas

- **Cálculo real por placa e máquina:** o custo considera filamento por grama, perda técnica, energia, manutenção, embalagem e custo/hora específico da impressora (A1 Mini vs. A1 Combo).
- **Proteção contra faixas de taxa:** o sistema alerta automaticamente sobre faixas de preço com comissão desfavorável na Shopee (ex.: R$ 80,00 a R$ 104,90) e simula quando a venda em **kit** aumenta o lucro líquido por peça.
- **Controle de custo de infraestrutura:** painel hospedado na Vercel, banco no Supabase (plano gratuito), n8n/scripts em container Docker e modelos LLM em cota controlada com fallback.

---

## Stack

- **Frontend / Backend:** Next.js 16, React 19, TypeScript, Tailwind CSS, middleware de autenticação (`HttpOnly`)
- **Automação e Integrações:** n8n (workflows/webhooks), Python, Node.js, Shopee Open API v2, Google Drive API, processamento `.xlsx`
- **Dados:** Supabase (PostgreSQL com RLS)
- **IA:** Google Gemini (`@google/genai`) com Claude como contingência
- **Infraestrutura:** Docker, VPS Linux, Vercel

---

## Linha do tempo

| Período | Evolução |
|---|---|
| jul/2026 | Versão inicial: autenticação Shopee Open API, banco Supabase e painel base |
| set/2026 | Leitura de relatórios `.xlsx` do Seller Center e cálculo real por ficha técnica/máquina |
| out–nov/2026 | Fluxos de automação, validação estrita de SEO por IA e simulador de kit/margem |
| dez/2026 | Radar de Oportunidades (Google Suggest BR + deduplicação), autenticação backend com sessão `HttpOnly` e consolidação da vitrine |

---

*Tecnoze 3D · Salvador-BA*
