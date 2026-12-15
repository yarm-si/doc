---
id: comunicacao-atribuicao-e-pool-de-atendimento
title: "Como Configurar Atribuição Automática, Pool e Realocação no Inbox"
slug: /comunicacao/atribuicao-e-pool-de-atendimento
category: "Comunicação & Canais"
audience: [merchant, admin, gestor]
module_key: null
summary: "Regra de distribuição do inbox por canal: quem pode receber conversas (pool), auto-atribuição quando a IA está desligada, estratégia (menos ocupado ou aleatório) e realocação se ninguém responder. Vale para WhatsApp, Instagram, Slack e demais canais da Caixa de Entrada."
keywords: ["atribuicao", "auto atribuir", "pool de atendimento", "realocacao", "overflow", "menos ocupado", "round robin", "departamento", "equipe", "inbox", "caixa de entrada", "canal", "whatsapp", "instagram", "slack", "aplicativo"]
panel_path: null
related_features: ["inbox", "whatsapp", "instagram", "slack", "ai_agent", "team"]
updated_at: "2026-12-14"
---

# Como Configurar Atribuição Automática, Pool e Realocação no Inbox

A distribuição de atendimentos é uma **regra do inbox por canal**, não um recurso exclusivo do WhatsApp. Cada canal conectado (WhatsApp, Instagram Direct, Slack, Messenger, chat do site e outros que entram na Caixa de Entrada) pode definir **quem pode receber** conversas e **como** elas são distribuídas.

Essas regras **não** controlam quem vê a caixa de entrada: controlam o **pool de atribuição** (quem pode ser dono da conversa), a **auto-atribuição**, a **estratégia** e o que acontece se o responsável **não atender**.

A configuração principal fica no **aplicativo**, na tela de gestão de cada canal conectado. O painel web legado pode ainda exibir parte dessas opções enquanto a migração completa.

---

## 1. Pré-requisitos

1. Pelo menos um **canal** conectado e ativo na Caixa de Entrada.
2. Equipe cadastrada (membros ativos). Para pool por **departamento**, os departamentos devem existir e ter membros vinculados.
3. Permissão para gerenciar canais / integrações na função do usuário.

---

## 2. Onde Acessar no Aplicativo

1. Abra **Apps > Integrações** (ou o atalho do canal, ex.: WhatsApp / Instagram).
2. Toque no canal conectado (número, conta ou workspace).
3. Na tela do canal, role até a seção **Atribuição**.

No aplicativo, a seção já está disponível para **WhatsApp** e **Instagram**. Nos demais tipos de canal, a mesma lógica de `conversation_settings` do inbox vale no backend; a UI nativa segue sendo expandida conforme cada integração ganha tela de gestão no app.

---

## 3. Opções da Seção Atribuição

### 1. Atribuir automaticamente
* Quando **ligado** e o **Agente de IA do canal estiver desligado**, novas conversas recebem um responsável do pool na criação.
* Com a **IA ligada**, a conversa segue no atendimento automático; a atribuição humana entra no **transbordo** (handover) ou quando um operador assume.
* Estratégias:
  * **Menos ocupado** (padrão): escolhe quem tem menos conversas abertas naquele canal (entre quem está no pool e tem acesso ao chat).
  * **Aleatório:** sorteia alguém do pool elegível.

### 2. Quem pode ser atribuído (pool)
| Modo | Comportamento |
| :--- | :--- |
| **Todos com acesso ao chat** | Qualquer membro com permissão de chat pode receber a conversa. |
| **Departamentos selecionados** | Só membros dos departamentos marcados entram no pool. |
| **Membros selecionados** | Só as pessoas marcadas entram no pool. |

* O pool também limita **transferências**, **seleção de responsável no chat** e **sugestões do Copiloto** para esse canal.
* **Não** é o mesmo que [canal de WhatsApp restrito](../whatsapp/canal-restrito-para-equipe.md): o modo restrito bloqueia **quem pode mandar mensagem para o número**; o pool define **quem da equipe pode ser dono** da conversa em qualquer canal do inbox.

### 3. Reabrir conversas fechadas
* Se o contato enviar mensagem depois que a conversa foi resolvida, o sistema pode **reabrir** automaticamente (conforme o toggle).

### 4. Realocar se não atender (overflow)
* Quando ligado, o canal usa uma sequência de **passos** enquanto a conversa permanece sem resposta do responsável:
  * **Lembrar responsável** — notifica quem está atribuído.
  * **Próximo do pool** — reatribui para outro elegível (respeitando a estratégia).
  * **Gestor do pool** — tenta um gestor/líder elegível no pool.
* Cada passo tem um tempo em minutos (ex.: 15, 30).
* **Máx. realocações** limita quantas trocas de responsável o overflow pode fazer; ao esgotar, a conversa pode ficar **sem dono** (fila de não atribuídas), para alguém assumir manualmente.

---

## 4. Como Funciona no Dia a Dia

```mermaid
flowchart TD
  A[Nova mensagem em qualquer canal do inbox] --> B{IA do canal ligada?}
  B -->|Sim| C[Atendimento por IA]
  B -->|Não| D{Auto-atribuir ligado?}
  D -->|Sim| E[Atribui alguém do pool]
  D -->|Não| F[Fica sem dono / fila]
  E --> G{Overflow ligado e sem resposta?}
  G -->|Sim| H[Lembra / próximo / gestor]
  G -->|Não| I[Permanece com o responsável]
  C --> J[Transbordo humano usa o mesmo pool]
```

* **Assumir / transferir** no inbox continua disponível; a lista de destinatários respeita o pool **daquele** canal.
* Cada canal tem suas próprias configurações: o pool do WhatsApp da loja pode ser diferente do Instagram ou do Slack.
* O sistema registra ciclos de atribuição (quem ficou responsável e por quanto tempo) para relatórios de operação no cluster de Comunicação, quando disponíveis no painel.

---

## 5. Dúvidas Frequentes

### Isso vale só para WhatsApp?
* Não. É regra de **inbox por canal**. WhatsApp e Instagram já expõem a seção no aplicativo; os demais canais compartilham o mesmo modelo de atribuição no atendimento omnichannel.

### A atribuição automática não acontece. Por quê?
* Confira se a **IA do canal está desligada** — com IA ativa, o auto-assign na criação não roda.
* Confira se o pool tem pelo menos um membro elegível (departamento/usuários corretos e com acesso ao chat).

### Pool por departamento vs canal restrito — qual usar?
* Use **pool** para distribuir atendimento entre setores (ex.: só Vendas recebe conversas deste canal).
* Use **canal restrito** (WhatsApp) para impedir que clientes externos falem com um número interno/de testes. Veja [Canal restrito](../whatsapp/canal-restrito-para-equipe.md).

### Onde fica a configuração no painel web?
* Prefira o **aplicativo**. No painel legado, parte das opções ainda pode aparecer em **Comunicação > Canais > editar canal > IA & Conversas**.
