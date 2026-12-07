---
id: whatsapp-campanhas-whatsapp
title: "Como Criar e Disparar Campanhas de Mensagens em Massa no WhatsApp"
slug: /comunicacao/whatsapp/campanhas-whatsapp
category: "Comunicação & WhatsApp"
audience: [merchant, gestor, admin]
module_key: "campaigns"
summary: "Guia completo para criar campanhas de marketing pelo WhatsApp: segmentação inteligente de clientes, seleção de modelos aprovados pela Meta, controle de disparos e atendimento contextual nas respostas."
keywords: ["campanhas", "whatsapp", "disparo em massa", "marketing whatsapp", "templates meta", "segmentação de clientes", "link on reply"]
panel_path: "/company/{tenant}/support/campaigns"
related_features: ["campaigns", "whatsapp", "contacts", "coupons"]
updated_at: "2026-11-23"
---

# Como Criar e Disparar Campanhas de Mensagens em Massa no WhatsApp

O módulo de **Campanhas de WhatsApp** permite que sua empresa envie mensagens promocionais, novidades e ofertas direcionadas diretamente para a lista de contatos do seu negócio, utilizando a API Oficial do WhatsApp (Meta) com segurança total contra banimentos.

---

## 1. Pré-requisitos

1. Canal oficial de WhatsApp conectado e com status ativo em **Comunicação > Canais**.
2. Ter pelo menos um **Modelo de Mensagem (Template da Meta)** da categoria `Marketing` aprovado pelo painel da Meta ou gerado na plataforma.
3. Saldo de créditos de disparo ativo na sua conta.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse o menu **Comunicação**.
2. Clique em **Campanhas** (`/support/campaigns`). Campanhas também aparece no submenu lateral das telas de Comunicação, ao lado de Canais e Modelos de Mensagem.
3. Você verá a listagem de campanhas criadas, status de envio (*Rascunho*, *Em Envio*, *Concluída*, *Pausada*), total de destinatários e taxas de entrega.

---

## 3. Passo a Passo Prático

### Como Criar e Agendar uma Nova Campanha

1. Na tela de Campanhas, clique no botão **+ Nova Campanha**.
2. **Identificação da Campanha:**
   * Dê um nome interno (ex: *Promoção de Sexta-feira - Clientes VIP*, *Retorno de Clientes Sumidos*).
3. **Seleção do Template Oficial da Meta:**
   * Escolha o modelo de mensagem aprovado. O sistema exibirá a prévia do texto e os botões de ação que o cliente verá no celular.
   * Se o modelo contiver variáveis personalizadas (como `{{1}}` para o primeiro nome do cliente), o sistema preencherá automaticamente cada envio com os dados reais de cada contato.
4. **Definição do Público-Alvo (Segmentação Inteligente):**
   * Você pode filtrar exatamente quem receberá a mensagem:
     * **Todos os Contatos:** Base geral de clientes cadastrados.
     * **Nível de Fidelidade (Tiers):** Somente clientes *Ouro*, *Prata* ou *Bronze*.
     * **Comportamento de Compra:** Clientes que compraram nos últimos 30 dias ou clientes que não compram há mais de 60 dias (reativação).
     * **Clientes que Já Utilizaram Cupons:** Foco em consumidores sensíveis a preço.
   * O sistema calcula em tempo real o número exato de contatos elegíveis e a estimativa de créditos necessários para a campanha.
5. **Revisão e Disparo:**
   * Escolha entre **Disparar Agora** ou **Agendar para uma Data e Hora Específica**.
   * Clique em **Iniciar Campanha**.

---

## 4. O que Acontece Quando o Cliente Responde? (Link-on-Reply)

Uma das maiores vantagens da plataforma é a tecnologia de **reconexão automática no atendimento**:
1. Quando a campanha é enviada, a mensagem sai pelo número oficial da sua empresa.
2. Assim que o cliente responde com uma dúvida ou confirmação de interesse:
   * A mensagem da campanha é inserida no topo da conversa na **Caixa de Entrada (Inbox)**.
   * O atendente humano (ou o **Agente de IA**) enxerga exatamente qual oferta o cliente recebeu.
   * O Agente de IA atende o cliente de forma contextualizada, respondendo dúvidas sobre a promoção e já direcionando para a agenda ou para a compra.

---

## 5. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### Posso enviar qualquer texto livre em massa pelo WhatsApp?
Não. Para disparos em massa fora da janela de 24 horas de atendimento, a Meta exige que o conteúdo seja um **Template de Mensagem previamente aprovado**. Isso protege o seu número e garante altas taxas de entrega.

### O que acontece se acabarem os créditos durante o disparo?
Se o saldo de créditos atingir o limite durante o envio, a campanha será pausada automaticamente com o status `Pausada por Créditos`. Assim que você recarregar os créditos, poderá retomar o envio exatamente de onde parou sem duplicar mensagens para quem já recebeu.

### Meu número corre risco de banimento ao usar o módulo de Campanhas?
Não. Todos os disparos são realizados através da API Oficial de Nuvem da Meta (Cloud API), respeitando as diretrizes oficiais de entrega e cadência de pacotes (chunks), o que elimina os riscos de bloqueio associados a ferramentas piratas não oficiais.
