---
id: comunicacao-como-conectar-slack
title: "Como Conectar o Slack e Atender pelo Inbox"
slug: /comunicacao/slack/como-conectar
category: "Comunicação & Canais"
audience: [merchant, admin, gestor, operador]
module_key: null
summary: "Conecte o workspace Slack da empresa ao painel para receber DMs e menções na Caixa de Entrada, responder pelo atendimento omnichannel e criar fluxos automáticos por palavra-chave."
keywords: ["slack", "conectar slack", "inbox", "caixa de entrada", "dm slack", "menção", "automacao slack", "canais"]
panel_path: "/company/{tenant}/support/channels/slack/connect"
related_features: ["inbox", "automation_flows", "contacts"]
updated_at: "2026-12-14"
---

# Como Conectar o Slack e Atender pelo Inbox

A plataforma permite conectar o **workspace Slack** da sua empresa para centralizar conversas na **Caixa de Entrada**, junto com WhatsApp, Messenger, Instagram e o chat do site.

Depois de conectar, a equipe responde pelo painel e você pode criar **fluxos de automação** que reagem a mensagens do Slack (por exemplo, palavra-chave → resposta automática).

---

## 1. Pré-requisitos

1. **Permissão de administrador** (ou permissão para instalar apps) no workspace Slack da empresa.
2. Acesso de **administrador/gestor** no painel da empresa, com cota de canais Slack disponível no plano (`max_channels_by_type.slack`).
3. Enquanto o recurso estiver em **Beta**, o card Slack só aparece se a plataforma liberar a empresa (ForceOn). Sem liberação, a integração não fica visível em Canais / Integrações.
4. Para menções em canais públicos: após instalar, **convidar o bot** aos canais onde a equipe quiser ser mencionada.

> A conexão usa o aplicativo Slack da plataforma (OAuth). Não é necessário criar um app Slack próprio da loja.

---

## 2. Onde Acessar no Painel

1. No menu lateral, abra **Comunicação > Canais**.
2. Clique em **Conectar Canal** / **+ Novo Canal**.
3. Selecione o card **Slack**.
4. Você entra na tela **Conectar Slack** (`Comunicação > Canais > Conectar Slack`).

Atalho pelo hub de integrações: card de canais de comunicação com link para a mesma tela de conexão.

---

## 3. Passo a Passo — Conectar o Workspace

1. Na tela **Conectar Slack**, revise o que a integração libera (inbox, automações, respostas no mesmo fio).
2. Clique em **Conectar Slack** (ou **Conectar outro workspace** se já existir um).
3. Uma janela segura do Slack abre: faça login, escolha o workspace e autorize as permissões do bot.
4. Ao concluir, a janela fecha e o painel mostra o workspace como **conectado / ativo**.
5. Se a cota de canais do plano estiver esgotada, o botão fica bloqueado com a mensagem de upgrade — ajuste o plano antes de tentar de novo.

### O que passa a funcionar

| Origem no Slack | O que acontece no painel |
|-----------------|--------------------------|
| **DM** para o bot | Abre (ou atualiza) uma conversa na Caixa de Entrada |
| **@menção** ao bot em um canal | Abre conversa vinculada àquele fio/canal |
| Resposta do atendente no Chat | A mensagem de texto volta para o mesmo DM ou fio no Slack |

---

## 4. Atendimento na Caixa de Entrada

1. Acesse **Comunicação > Chat**.
2. Na fila, abra a conversa marcada como canal **Slack**.
3. Responda com **texto** pelo painel (MVP: foco em texto; mídia rica fica para evoluções futuras).
4. Use as mesmas ações do omnichannel: assumir, transferir, tags e ficha do contato. A **distribuição automática** (pool, auto-atribuir, realocação) é regra do inbox por canal — veja [Atribuição, pool e realocação](atribuicao-e-pool-de-atendimento.md).

### Boas práticas

* Peça à equipe que inicie o contato com uma **DM ao bot** ou uma **menção** clara (`@NomeDoApp`) em canais onde o bot foi convidado.
* Cada pessoa no Slack vira um **contato** no CRM vinculado ao canal; o histórico fica na conversa do Support.
* Se o bot for removido do workspace ou o token for revogado, o canal pode falhar ao enviar — reconecte pela mesma tela **Conectar Slack**.

---

## 5. Automações com Slack

Com o canal ativo, em **Automações > Fluxos** você pode:

1. Criar um fluxo (ou usar o modelo **Slack: palavra-chave → resposta automática** na galeria, quando disponível).
2. No gatilho, escolher o evento **Mensagem Slack recebida**.
3. Configurar:
   * Workspace (opcional: qualquer um ou um canal Slack específico).
   * Superfície: DM, somente menção, ou ambos.
   * Palavras-chave e cooldown.
4. Adicionar o bloco **Enviar mensagem Slack** (texto; opção de responder no mesmo fio).
5. Opcional: **Aplicar tag**, **Contexto para IA (Handoff)**, condições e esperas.
6. **Validar** e **Publicar** o fluxo.

**Importante:** quando um fluxo casa com a mensagem, a resposta automática do fluxo tem prioridade e o agente de IA do canal **não** responde em duplicidade naquela mensagem.

Detalhes gerais do editor: [Automações e Fluxos em Canvas](../automacoes/fluxos-de-automacao.md).

---

## 6. Configurações e Limites (MVP)

* **Janela de 24h da Meta:** não se aplica ao Slack.
* **Mídia / Block Kit / arquivos ricos:** fora do MVP de produto; use texto no atendimento e nas automações.
* **Slack Connect / workspaces externos de clientes:** fora do escopo atual (workspace da própria empresa).
* **Notificações internas da equipe no Slack** (alertas de sistema): canal diferente; este guia trata do **canal de conversa** no inbox.

---

## 7. Dúvidas Frequentes e Problemas

**A janela do Slack não abre.**  
Permita pop-ups do domínio do painel e tente de novo.

**Conectei, mas não chega mensagem.**  
Confirme que a pessoa enviou **DM ao bot** (não a outro usuário) ou **mencionou o bot** em um canal onde ele foi convidado. Peça ao admin da plataforma para validar a URL de eventos do app Slack.

**Consigo ver a mensagem, mas a resposta do painel não aparece no Slack.**  
Verifique se o canal está **Ativo** na listagem de Canais. Se estiver com erro, use **Conectar Slack** de novo no mesmo workspace.

**O fluxo não responde.**  
Confira se o fluxo está **Publicado** e ativo, se a palavra-chave bate com o texto (sem diferenciar maiúsculas/minúsculas no match “contém”) e se a superfície (DM vs menção) está correta.

**Posso conectar mais de um workspace?**  
Sim, desde que a cota de canais do plano permita. Cada workspace vira um canal Slack separado na empresa.
