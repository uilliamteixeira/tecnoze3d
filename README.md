# Tecnoze OS

**Plataforma de performance de tráfego pago, triagem comercial 24×7 via WhatsApp e gestão financeira para venda direta B2B/B2C.**

> **Nota de evolução (dez/2026):** Este projeto nasceu focado em automação e SEO para **Shopee**. A partir de dezembro de 2026, a operação passou por um **pivô estratégico para 100% Venda Direta (B2B/B2C)** em Salvador e RMS — desacoplando os módulos de marketplace para conectar **Meta Ads + WhatsApp 24×7 + Orçamentos** com foco em margem real e escala local.

A Tecnoze 3D é uma operação enxuta em Salvador-BA com três impressoras (1 Bambu Lab A1 Combo e 2 A1 Mini). O **Tecnoze OS** conecta a **Meta Marketing API** diretamente ao atendimento automatizado no **WhatsApp** (`n8n` + Evolution API + Chatwoot) e ao fechamento de orçamentos no **Supabase**, medindo do custo por clique até o **Lucro Líquido Real** no caixa.

> Este repositório é a vitrine técnica do projeto (arquitetura, fluxos e decisões). O código-fonte de produção e os dados da operação permanecem em repositório privado.

---

## O painel em produção

*(Nas capturas, dados de clientes e valores financeiros sensíveis estão ocultos via Modo Privacidade.)*

### 1. Performance Meta Ads & Fundo de Funil
Sincronização automática com a **Meta Marketing API (Graph API v21.0)** puxando orçamento diário (`daily_budget`), gasto real, impressões, alcance, frequência, CTR, CPC, CPM e conversas iniciadas. Cruzamento com o banco para exibir **Conversão WhatsApp → Venda**, **Ticket Médio**, **CAC**, **ROAS Real** e **Lucro Líquido Real** (com separação estrita entre vendas de tráfego pago e caixa orgânico).

![Performance Meta Ads & Fundo de Funil](docs/img/09_meta_ads_funil.png)

### 2. Assistente IA de Stop Loss & Execução Direta na Meta API
O painel envia automaticamente as métricas sincronizadas + conversões por criativo para o **Gemini**, que retorna a recomendação direta (**Manter**, **Escalar +25%** ou **Pausar / Trocar Criativo**). Com confirmação do operador, o sistema executa `PAUSE` ou `daily_budget +25%` direto na Graph API da Meta em 1 clique.

![Assistente IA de Stop Loss & Escala](docs/img/10_assistente_ia_stop_loss.png)

### 3. Pipeline de Leads WhatsApp (n8n + Evolution + Chatwoot)
Triagem multimodal 24×7 que transcreve áudios, lê imagens de referência, envia fotos reais de produtos sob demanda e qualifica os leads automaticamente para o gerador de orçamentos em PDF/A4 (com **Termômetro de Margem 50%–80%**).

![Pipeline de Leads WhatsApp](docs/img/11_pipeline_whatsapp_leads.png)

---

## Arquitetura

```mermaid
flowchart LR
    subgraph Trafego["Aquisição (Meta Ads)"]
        META["Meta Marketing API (Graph v21.0)"]
        WA["Click-to-WhatsApp (Salvador & RMS)"]
    end

    subgraph Atendimento["Atendimento 24x7 (Docker)"]
        EVO["Evolution API (WhatsApp)"]
        CW["Chatwoot (Inbox & Handoff)"]
        N8N["n8n (Agente IA + Mídia + Webhooks)"]
    end

    subgraph App["Aplicação e Dados"]
        NEXT["Tecnoze OS — Next.js 16 (Vercel)"]
        AUTH["Middleware Auth + Sessão HttpOnly"]
        DB["Supabase (PostgreSQL)"]
    end

    subgraph IA["Camada de IA"]
        GEM["Gemini (Áudio, Visão e Decisão Ads)"]
    end

    WA --> EVO <--> CW
    CW <--> N8N
    N8N <--> GEM
    N8N --> NEXT
    META <--> NEXT
    NEXT --> AUTH --> DB
    NEXT --> GEM
```

---

## Confiabilidade, logs e sustentação dos fluxos

- **Separação estrita Orgânico × Tráfego Pago:** pedidos orgânicos/manuais não contaminam o CAC, ROAS ou lucro atribuído às campanhas do Meta Ads.
- **Triagem multimodal 24×7:** o agente no `n8n` transcreve áudios, lê imagens de referência, envia fotos reais de produtos sob demanda (`sendMedia`) e transfere para o humano apenas leads qualificados.
- **Segurança:** autenticação no backend via middleware com sessão `HttpOnly`, tokens da Meta API protegidos em variáveis de ambiente na Vercel e execução de ações críticas (`PAUSE` / `SCALE_25`) apenas após confirmação explícita.

---

## Stack

- **Frontend / Backend:** Next.js 16, React 19, TypeScript, Tailwind CSS, middleware `HttpOnly`
- **Automação & Mensageria:** n8n, Evolution API, Chatwoot, Docker
- **Integrações:** Meta Marketing API (`v21.0`), Google Gemini (`@google/genai`)
- **Dados & Hospedagem:** Supabase (PostgreSQL), Vercel

---

## Linha do tempo

| Período | Evolução |
|---|---|
| jul–nov/2026 | Versão inicial: automação de marketplace, cálculo real por placa/máquina e leitura `.xlsx` |
| dez/2026 (v1) | Radar de Oportunidades, autenticação `HttpOnly` e consolidação da vitrine |
| dez/2026 (v2) | **Pivô 100% Venda Direta:** desacoplamento de marketplace, integração Meta Marketing API (`v21.0`), funil WhatsApp 24×7 (`n8n` + Evolution + Chatwoot), Termômetro de Margem, Modo Privacidade e execução direta de Stop Loss / Escala +25% |

---

*Tecnoze 3D · Salvador-BA*
