---
id: whatsapp-templates-e-reguas-meta
title: "Modelos de Mensagens (Templates da Meta) e Réguas de Comunicação"
slug: /comunicacao/whatsapp/templates-e-reguas-meta
category: "Comunicação & WhatsApp"
audience: [merchant, admin, gestor]
module_key: null
summary: "Entenda como funcionam os modelos de mensagem aprovados pela Meta para envio ativo de notificações, confirmações de agendamento, carimbos e réguas automáticas."
keywords: ["templates whatsapp", "modelos de mensagem", "meta templates", "mensagens ativas", "janela 24 horas", "notificacao whatsapp"]
panel_path: "/company/{tenant}/support/message-templates"
related_features: ["whatsapp", "automations", "loyalty", "appointments"]
updated_at: "2026-11-29"
---

# Modelos de Mensagens (Templates da Meta) e Réguas de Comunicação

Para enviar mensagens proativas pelo WhatsApp (quando a sua empresa inicia o contato ou após 24 horas da última mensagem do cliente), a Meta exige o uso de **Modelos de Mensagens (Templates)** pré-aprovados.

A plataforma sincroniza automaticamente os templates aprovados na sua conta comercial da Meta e permite utilizá-los em réguas automáticas de fidelidade, avisos de agendamentos e comunicações pós-venda.

---

## 1. O que é a Janela de 24 Horas do WhatsApp?

* **Janela Aberta (Mensagens Livres):** Quando o cliente envia uma mensagem para a sua empresa, abre-se uma janela de 24 horas onde você e os Agentes de IA podem enviar respostas em texto livre sem custo adicional de disparo.
* **Janela Fechada (Apenas Templates Aprovados):** Para iniciar um contato fora dessa janela (ex: avisar que um cartão de carimbos foi preenchido, enviar lembrete de agendamento ou notificar cashback), é obrigatório utilizar um **Template aprovado pela Meta**.

---

## 2. Onde Acessar no Painel

1. Acesse o menu lateral: **Comunicação > Canais** e, no submenu da tela, clique em **Template de Mensagens** (`/support/message-templates`).
2. Você verá a listagem de todos os modelos de mensagens cadastrados na sua conta, com status de aprovação (`Aprovado`, `Pendente`, `Rejeitado`), categoria e idioma.

---

## 3. Sincronização Automática com a Meta

Se você criou ou editou templates diretamente no Gerenciador de Negócios da Meta (WhatsApp Manager):
1. Acesse **Comunicação > Canais**.
2. Na linha do seu canal de WhatsApp, clique no botão **Sincronizar Templates** (ou acesse a tela de Modelos de Mensagem e clique no botão de sincronização).
3. O sistema importará os novos modelos, seus botões, mídias e variáveis dinâmicas em segundo plano.

---

## 4. Variáveis Dinâmicas nos Templates

Os templates utilizam variáveis dinâmicas que a plataforma preenche automaticamente no momento do envio:
* `{{nome_cliente}}`: Nome do cliente/contato.
* `{{nome_empresa}}`: Nome fantasia da sua loja.
* `{{saldo_pontos}}` / `{{saldo_cashback}}`: Saldo atualizado do cliente.
* `{{link_portal_fidelidade}}`: Link seguro para o Portal do Cliente acompanhar seus cartões e benefícios.
* `{{data_agendamento}}` / `{{horario_agendamento}}`: Informações de data e hora para lembretes de serviços.

---

## 5. Réguas e Fluxos de Automação Disponíveis

A plataforma utiliza templates oficiais para disparar comunicações automáticas pré-configuradas e jornadas personalizadas no editor visual em **Automações > Fluxos** (veja o guia completo em [Automações e Fluxos em Canvas](file:///Users/elvislopes/Documents/Projects/erpsaas/docs/product/automacoes/fluxos-de-automacao.md)):

> [!NOTE]
> Nos blocos de envio de WhatsApp dentro dos **Fluxos**, você pode manter o canal em **Padrão da empresa (automático)** e utilizar o template padrão do sistema sem precisar reconfigurar manualmente cada automação.

| Evento de Disparo | Quando Ocorre | Conteúdo Enviado |
| :--- | :--- | :--- |
| **Boas-Vindas ao Cliente** | Primeiro cadastro no balcão ou PDV | Mensagem de agradecimento e link do Portal do Cliente. |
| **Carimbo Recebido** | Após pontuar um selo no PDV/Fidelidade | Quantidade de carimbos acumulados e quantos faltam para o prêmio. |
| **Cartão Fidelidade Completo** | Ao atingir a meta da cartela | Parabéns e instruções para retirar a recompensa. |
| **Cashback Acumulado** | Após uma compra com retorno financeiro | Valor creditado e saldo total disponível para a próxima compra. |
| **Lembrete de Agendamento** | Horas antes do atendimento marcado | Detalhes do serviço, profissional e endereço. |

---

## 6. Boas Práticas e Recomendações

1. **Mantenha uma Boa Reputação:** Evite disparos em massa excessivos para contatos que não solicitaram mensagens, garantindo a classificação de alta qualidade (*Quality Rating*) do seu número na Meta.
2. **Botões de Ação:** Prefira modelos com botões de link direto (ex: *"Ver meu saldo"*, *"Confirmar Presença"*), que aumentam a taxa de engajamento dos clientes.
