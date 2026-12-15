---
id: comecando-primeiros-passos
title: "Visão Geral da Plataforma e Guia de Primeiros Passos (Get Started)"
slug: /comecando/primeiros-passos
category: "Começando"
audience: [merchant, admin, gestor, operador]
module_key: null
summary: "Conheça o ecossistema integrado da plataforma e siga o guia de primeiros passos para configurar sua empresa, conectar o WhatsApp, ativar programas de fidelidade e realizar as primeiras vendas em minutos."
keywords: ["get started", "comecando", "primeiros passos", "visao geral", "guia rapido", "onboarding", "configurar empresa"]
panel_path: "/company/{tenant}/onboarding"
related_features: ["onboarding", "whatsapp", "loyalty", "sales", "catalog"]
updated_at: "2026-12-14"
---

# Visão Geral da Plataforma e Guia de Primeiros Passos (Get Started)

Bem-vindo à plataforma! Esta solução foi desenvolvida para **descomplicar a gestão do seu negócio**, reunindo em um único lugar as ferramentas que antes ficavam espalhadas em dezenas de sistemas diferentes: Frente de Caixa (PDV), Programas de Fidelidade, Atendimento no WhatsApp, Agendamentos e Inteligência Artificial.

---

## 🌟 O Ecossistema Integrado

A plataforma conecta cinco pilares fundamentais para o crescimento sustentável e a gestão eficiente de comércios e serviços locais:

```mermaid
graph TD
    A[Sua Empresa no Centro] --> B[1. Vendas & PDV]
    A --> C[2. Fidelidade & Retenção]
    A --> D[3. Comunicação & WhatsApp]
    A --> E[4. Inteligência Artificial]
    A --> F[5. Gestão Financeira & Comissões]
    
    B -->|Identifica Cliente| C
    C -->|Notifica Saldo & Cartela| D
    D -->|Atendimento Automático| E
    E -->|Consulta Preço & Agenda| B
    B -->|Sincroniza Caixa & Comissões| F
```

1. **Vendas & Frente de Caixa (PDV):** Registre vendas, emita pedidos e orçamentos, controle estoque e receba pagamentos via PIX, cartões ou dinheiro com agilidade no balcão.
2. **Fidelidade & Retenção de Clientes:** Elimine cartelas de papel com **Carimbos Digitais**, **Cashback** e **Pontos**. Seus clientes acompanham o saldo diretamente pelo WhatsApp e no Portal do Cliente, sem precisar baixar aplicativos.
3. **Comunicação Oficial no WhatsApp:** Centralize atendimentos em uma Caixa de Entrada Omnichannel conectada diretamente à API oficial da Meta (com opção de continuar usando o app no celular).
4. **Inteligência Artificial Nativa:** Atenda clientes automaticamente no WhatsApp 24/7 e conte com o **Copiloto de Gestão** no painel para analisar métricas, alterar preços e tirar dúvidas operacionais.
5. **Gestão Financeira & Comissões:** Acompanhe o fluxo de caixa em tempo real com conciliação automática das vendas do PDV, controle de contas bancárias e apuração de comissões da equipe com fechamento e emissão de extratos em poucos cliques.

---

## 🚀 Guia Prático: Seus Primeiros 15 Minutos na Plataforma

Siga esta trilha de 4 etapas para colocar sua operação no ar no mesmo dia:

### Passo 1: Configurar os Dados da Empresa (2 min)
1. Ao acessar o painel pela primeira vez, utilize o assistente de **Configuração Inicial (Onboarding)**.
2. Digite o nome da sua loja física para puxar endereço, telefone e horários automaticamente via **Google Places** (ou preencha manualmente).
3. Defina as cores da sua marca e faça o upload do seu logotipo.
* 🔗 **Painel:** `Configurações > Dados da Empresa`

### Passo 2: Conectar o WhatsApp da Loja (3 min)
1. No **aplicativo**, abra **Apps > Integrações > WhatsApp** (ou, no painel legado, **Comunicação > Canais > Conectar Canal > WhatsApp Business**).
2. Se você ainda não tem um Portfólio Empresarial da Meta nem um site próprio (e o módulo de Site estiver liberado no seu plano), use **Gerar meu domínio agora** quando o fluxo oferecer, para informar o site na Meta.
3. Escolha o modo de conexão:
   * **Com coexistência:** Recomendado para continuar usando o app WhatsApp Business no celular enquanto sincroniza tudo com a plataforma.
   * **Sem coexistência:** Atendimento 100% pelo sistema na nuvem, sem depender de celular conectado.
4. Conclua a autorização segura no popup da Meta. Depois, na tela do número, configure IA e **Atribuição** (pool da equipe) conforme a operação.
* 📖 **Guias:** [Como Conectar o WhatsApp](../whatsapp/como-conectar-whatsapp.md) · [Atribuição e pool no inbox](../comunicacao/atribuicao-e-pool-de-atendimento.md)

### Passo 3: Ativar o Programa de Fidelidade e Imprimir o QR Code (5 min)
1. Acesse **Fidelidade > Carimbos** (ou **Cashback**).
2. Crie sua primeira regra (ex: *10 carimbos = 1 prêmio* ou *5% de cashback na próxima compra*).
3. Acesse **Fidelidade > QR Code de Balcão**, baixe o cartaz em PDF e coloque na mesa ou balcão da sua loja.
4. Quando o cliente apontar a câmera do celular para o QR Code, ele iniciará uma conversa no seu WhatsApp e entrará automaticamente na sua base de clientes!
* 📖 **Guia completo:** [Como Criar Cartões de Carimbos](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/fidelidade/cartoes-de-carimbos.md) e [QR Code de Balcão](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/fidelidade/qr-code-de-balcao.md)

### Passo 4: Cadastrar seus Principais Itens e Realizar a Primeira Venda (5 min)
1. Cadastre seus produtos mais vendidos em **Catálogo > Produtos** (ou seus serviços em **Catálogo > Serviços**).
2. Abra a Frente de Caixa em **Vendas > PDV** (ou use o **PDV Fidelidade** para pontuação rápida).
3. Selecione o cliente informando o WhatsApp e conclua o primeiro lançamento.
4. Veja o cliente receber a notificação instantânea de confirmação no WhatsApp com o link da sua cartela digital!
* 📖 **Guia completo:** [Como Operar a Frente de Caixa (PDV Balcão)](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/vendas/pdv-balcao.md)

---

## 🧭 Para Onde Ir Agora?

Conforme sua operação evolui, explore os recursos avançados:
* **Automatizar Atendimento:** [Configurar Agente de IA no WhatsApp](../whatsapp/agente-ia-atendimento.md)
* **Distribuir conversas na equipe (inbox):** [Atribuição, pool e realocação](../comunicacao/atribuicao-e-pool-de-atendimento.md)
* **Criar Campanhas no WhatsApp:** [Disparo de Campanhas em Massa](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/whatsapp/campanhas-whatsapp.md)
* **Controlar Finanças e Comissões:** [Fluxo de Caixa](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/financeiro/transacoes-e-fluxo-de-caixa.md) e [Gestão de Comissões da Equipe](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/financeiro/comissoes-e-equipe.md)
* **Gerenciar Equipe e Permissões:** [Cargos e Horários de Atendimento](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/configuracoes/equipe-e-permissoes.md)
* **Criar Canal Interno para Colaboradores:** [Canal de WhatsApp Restrito para a Equipe](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/whatsapp/canal-restrito-para-equipe.md)
* **Publicar sua Vitrine Digital:** [Como Configurar o Mini-Site da Loja](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/marketing/mini-site-vitrine.md)
* **Conectar Agenda ao Google:** [Sincronização com Google Calendar](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/agendamentos/integracao-google-calendar.md)
* **Usar o Assistente do Gestor:** [Copiloto de IA para Gestão do Negócio](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/ia/copilot-do-gestor.md)
