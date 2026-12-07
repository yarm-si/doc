---
id: configuracoes-central-de-notificacoes
title: "Como Utilizar a Central de Notificações e Configurar Alertas"
slug: /configuracoes/central-de-notificacoes
category: "Configurações"
audience: [merchant, gestor, admin, operador]
module_key: null
summary: "Guia completo sobre a Central de Notificações da plataforma: alertas no sino da barra superior, notificações push no navegador e preferências de e-mail para agendamentos, vendas e atendimento."
keywords: ["notificações", "alertas", "sino", "push", "central de notificações", "avisos de agendamento", "avisos de vendas"]
panel_path: "/company/{tenant}/settings/notification-center"
related_features: ["notifications", "appointments", "sales", "inbox"]
updated_at: "2026-12-07"
---

# Como Utilizar a Central de Notificações e Configurar Alertas

A **Central de Notificações** mantém você e sua equipe sempre informados sobre os acontecimentos críticos da empresa em tempo real: novos agendamentos confirmados, cancelamentos, vendas realizadas, novas conversas no WhatsApp e avisos sobre créditos.

---

## 1. Onde Acessar no Painel

Você pode acompanhar as notificações de duas formas práticas:
1. **Sino de Notificações na Barra Superior (Topbar):** Localizado no topo do painel, ao lado do botão do Copiloto e do saldo de créditos. Mostra um contador vermelho de alertas não lidos com atualização instantânea sem precisar recarregar a página.
2. **Página Completa da Central:** Acesse **Configurações > Notificações** (`/settings/notification-center`).

---

## 2. Tipos de Alertas Notificados

A plataforma envia alertas automáticos para os eventos operacionais mais importantes:

| Categoria | Evento Disparador | O que é informado |
|---|---|---|
| **Agendamentos** | Novo Agendamento Criado | Nome do cliente, serviço agendado, profissional e horário marcado. |
| **Agendamentos** | Agendamento aguardando confirmação | Alerta prioritário para administradores e profissional atribuído quando um agendamento ou remarcação precisa de confirmação da equipe antes de notificar o cliente. |
| **Agendamentos** | Agendamento Cancelado | Alerta imediato de desistência ou cancelamento com liberação de horário na agenda. |
| **Vendas** | Venda Finalizada | Resumo do valor e itens vendidos na Frente de Caixa (PDV). |
| **Atendimento** | Nova Conversa no WhatsApp | Novo cliente aguardando atendimento na Caixa de Entrada. |
| **Atendimento** | Conversa Atribuída | Aviso direto para o operador quando um chamado for repassado para ele. |
| **Fidelidade** | Prêmio Alcançado | Alerta quando um cliente completa a cartela de carimbos ou resgata cashback. |
| **Sistema & Créditos** | Saldo Baixo de Créditos | Lembrete de recarga antes que campanhas ou mensagens automáticas sejam pausadas. |

---

## 3. Passo a Passo: Configurando suas Preferências

### Ativando Notificações Push no Navegador (Web Push)

Para receber notificações na tela do seu computador ou celular mesmo quando a aba da plataforma estiver minimizada:
1. Acesse **Configurações > Notificações**.
2. Na aba **Minhas Preferências**, localize o botão **Ativar Notificações Push**.
3. Uma caixa de diálogo do seu navegador (Chrome, Safari, Edge ou Firefox) perguntará se você permite notificações do site.
4. Clique em **Permitir**.
5. A partir desse momento, novos agendamentos e chamados emitirão um aviso sonoro e um balão no canto da tela do seu dispositivo.

---

### Personalizando Canais por Tipo de Evento

Cada usuário da equipe pode escolher onde deseja ser avisado para cada tipo de evento:
* **No Painel (In-App):** Balão no sino do sistema.
* **Notificação Push:** Alerta no desktop ou celular.
* **E-mail:** E-mail com detalhes do agendamento ou cancelamento.

Para alterar:
1. Na tela de **Preferências de Notificação**, marque ou desmarque as caixas de seleção correspondentes a cada evento.
2. Os administradores da empresa também podem configurar a aba **Padrões da Empresa**, definindo quais notificações são ativadas por padrão para novos membros da equipe.

---

## 4. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### Não estou recebendo os alertas sonoros no navegador. Como resolver?
Verifique se as permissões de notificação do site estão configuradas como "Permitidas" nas configurações do seu navegador (clique no ícone de cadeado ao lado da URL). Certifique-se também de que o modo "Não Perturbe" ou "Foco" do seu sistema operacional (Windows ou macOS) não esteja bloqueando notificações.

### Administradores recebem notificações de todos os profissionais?
Sim, por padrão, proprietários e administradores recebem notificações gerais da empresa. Já os profissionais da equipe recebem apenas notificações dos agendamentos e conversas direcionados especificamente a eles.
