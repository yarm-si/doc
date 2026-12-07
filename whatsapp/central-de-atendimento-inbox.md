---
id: whatsapp-central-de-atendimento-inbox
title: "Central de Atendimento e Caixa de Entrada Omnichannel"
slug: /comunicacao/whatsapp/central-de-atendimento-inbox
category: "Comunicação & WhatsApp"
audience: [merchant, gestor, operador]
module_key: null
summary: "Como gerenciar conversas, responder clientes em tempo real, transferir atendimentos entre operadores e aplicar etiquetas na Caixa de Entrada."
keywords: ["caixa de entrada", "inbox", "atendimento ao cliente", "chat", "mensagens whatsapp", "atribuir conversa", "respostas rapidas"]
panel_path: "/company/{tenant}/support/conversations"
related_features: ["whatsapp", "ai_agent", "contacts"]
updated_at: "2026-09-21"
---

# Central de Atendimento e Caixa de Entrada Omnichannel

A **Caixa de Entrada** centraliza todas as mensagens recebidas pelos seus canais de comunicação (como WhatsApp, chat do site e Slack) em uma interface única e organizada para a sua equipe.

---

## 1. Onde Acessar no Painel

No menu lateral, clique em **Comunicação > Chat**. A lista de **Conversas**, **Respostas Prontas** e **Tags** fica no submenu das telas de Comunicação (a partir de **Comunicação > Canais**).

---

## 2. Visão Geral da Tela de Atendimento

A tela de atendimento é dividida em três colunas principais:

```
+-------------------+--------------------------------+--------------------+
| 1. Fila de Chats  | 2. Painel Central da Conversa  | 3. Ficha Lateral   |
| - Minhas conversas| - Histórico de mensagens       | - Dados do cliente |
| - Não atribuídas  | - Envio de texto, áudio e foto | - Saldo fidelidade |
| - Resolvidas      | - Respostas rápidas            | - Etiquetas (Tags) |
+-------------------+--------------------------------+--------------------+
```

1. **Coluna Esquerda (Fila de Conversas):**
   * **Minhas:** Conversas atribuídas a você.
   * **Não Atribuídas:** Conversas na fila aguardando um atendente assumir.
   * **Todas / Resolvidas:** Histórico geral e conversas encerradas.
2. **Coluna Central (Conversa Ativa):**
   * Histórico cronológico das mensagens recebidas e enviadas.
   * Campo de resposta com suporte a texto formatado, emojis, anexos (imagens, PDFs, áudios) e **Respostas Rápidas** (`/atalho`).
3. **Coluna Direita (Contexto do Cliente):**
   * Nome, telefone, e-mail e histórico de compras.
   * Saldo de fidelidade (carimbos, pontos e cashback).
   * Etiquetas (*tags*) para categorizar o cliente (ex: *VIP*, *Orçamento Aberto*, *Dúvida Suporte*).

---

## 3. Principais Ações de Atendimento

### 1. Assumir ou Transferir uma Conversa
* Para começar a responder uma conversa nova, clique em **Assumir Atendimento**.
* Para transferir a conversa para outro membro da equipe, clique no menu de ações no topo da conversa e selecione **Transferir para Operador**.

### 2. Usar Respostas Rápidas
* Durante o atendimento, digite `/` no campo de texto para abrir a lista de respostas prontas cadastradas (ex: `/horarios`, `/chavepix`, `/endereco`).

### 3. Enviar Áudios e Arquivos
* Clique no ícone de microfone para gravar áudios diretamente pelo navegador ou no ícone de clipe para anexar fotos, orçamentos em PDF ou comprovantes.

### 4. Encerrar Conversa
* Quando o atendimento for finalizado, clique em **Resolver / Finalizar Conversa**. A conversa sairá da fila ativa e irá para a aba de conversas resolvidas.
* Se o cliente mandar uma nova mensagem no futuro, a conversa poderá ser reaberta automaticamente conforme as configurações do canal.

---

## 4. Integração com Agente de IA

Quando um Agente de IA está habilitado no canal:
* A conversa permanece sinalizada com o status de **Atendimento por IA**.
* Você pode visualizar as respostas automáticas acontecendo em tempo real.
* Para intervir manualmente, basta enviar uma mensagem: o sistema pausará as respostas automáticas da IA para essa conversa, garantindo que o operador humano assuma o controle sem interferências.
