---
id: whatsapp-central-de-atendimento-inbox
title: "Central de Atendimento e Caixa de Entrada Omnichannel"
slug: /comunicacao/whatsapp/central-de-atendimento-inbox
category: "Comunicação & WhatsApp"
audience: [merchant, gestor, operador]
module_key: null
summary: "Como gerenciar conversas, responder clientes em tempo real, transferir atendimentos entre operadores e aplicar etiquetas na Caixa de Entrada — incluindo como o pool e a atribuição automática do canal afetam a fila."
keywords: ["caixa de entrada", "inbox", "atendimento ao cliente", "chat", "mensagens whatsapp", "atribuir conversa", "respostas rapidas", "pool", "auto atribuir", "transferir"]
panel_path: "/company/{tenant}/support/conversations"
related_features: ["whatsapp", "ai_agent", "contacts", "instagram"]
updated_at: "2026-12-14"
---

# Central de Atendimento e Caixa de Entrada Omnichannel

A **Caixa de Entrada** centraliza as mensagens dos canais conectados (WhatsApp, Instagram Direct, chat do site, Slack e outros) em uma interface única para a equipe.

A **distribuição automática** (quem recebe a conversa) é uma regra do **inbox por canal**, configurada no **aplicativo**. Veja [Atribuição, pool e realocação](../comunicacao/atribuicao-e-pool-de-atendimento.md).

---

## 1. Onde Acessar

* **Painel web:** no menu lateral, **Comunicação > Chat**. Conversas, respostas prontas e tags ficam no submenu de Comunicação (a partir de **Comunicação > Canais**).
* **Aplicativo:** use a área de atendimento / chat disponível no app da empresa para operar o dia a dia no celular.

---

## 2. Visão Geral da Tela de Atendimento

A tela de atendimento no painel é dividida em três colunas principais:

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
   * **Não Atribuídas:** Conversas na fila aguardando um atendente assumir (comum quando o auto-assign está desligado, a IA está ativa ou o overflow esgotou as realocações).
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
* Para transferir, use **Transferir para Operador**. A lista de destinatários respeita o **pool de atribuição** do canal (todos com chat, departamentos ou membros selecionados).
* Se o canal tiver **auto-atribuir** ligado e a IA desligada, a conversa já pode chegar com responsável — veja [Atribuição e pool](../comunicacao/atribuicao-e-pool-de-atendimento.md).

### 2. Usar Respostas Rápidas
* Durante o atendimento, digite `/` no campo de texto para abrir a lista de respostas prontas cadastradas (ex: `/horarios`, `/chavepix`, `/endereco`).

### 3. Enviar Áudios e Arquivos
* Clique no ícone de microfone para gravar áudios diretamente pelo navegador ou no ícone de clipe para anexar fotos, orçamentos em PDF ou comprovantes.

### 4. Encerrar Conversa
* Quando o atendimento for finalizado, clique em **Resolver / Finalizar Conversa**. A conversa sairá da fila ativa e irá para a aba de conversas resolvidas.
* Se o cliente mandar uma nova mensagem no futuro, a conversa poderá ser reaberta automaticamente conforme o toggle **Reabrir conversas fechadas** do canal.

---

## 4. Integração com Agente de IA

Quando um Agente de IA está habilitado no canal:
* A conversa permanece sinalizada com o status de **Atendimento por IA**.
* Você pode visualizar as respostas automáticas acontecendo em tempo real.
* Para intervir manualmente, basta enviar uma mensagem: o sistema pausará as respostas automáticas da IA para essa conversa.
* No **transbordo** para humano, a escolha de responsável usa o mesmo **pool** e a mesma estratégia do canal.

---

## 5. Realocação quando ninguém responde

Se o canal tiver **Realocar se não atender** ativo, conversas atribuídas e sem resposta do responsável podem gerar lembretes, passar para o próximo do pool ou para um gestor, até o limite de realocações. Depois disso, a conversa pode voltar à fila **Não atribuídas**. Detalhes e tempos em [Atribuição, pool e realocação](../comunicacao/atribuicao-e-pool-de-atendimento.md).
