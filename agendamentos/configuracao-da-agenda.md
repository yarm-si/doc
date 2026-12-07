---
id: agendamentos-configuracao-da-agenda
title: "Como Configurar e Gerenciar a Agenda de Atendimentos"
slug: /agendamentos/configuracao-da-agenda
category: "Agenda & Agendamentos"
audience: [merchant, gestor, operador]
module_key: appointments
summary: "Guia para gerenciar a agenda de atendimentos, cadastrar profissionais, definir horários de trabalho, marcar novos serviços e gerenciar status."
keywords: ["agenda", "agendamentos", "marcar horario", "profissionais", "horario de funcionamento", "calendario de atendimento", "aguardando confirmacao", "confirmacao da equipe", "pre-agendamento"]
panel_path: "/company/{tenant}/appointments"
related_features: ["services", "team", "google_calendar", "whatsapp", "automations"]
updated_at: "2026-12-07"
---

# Como Configurar e Gerenciar a Agenda de Atendimentos

A **Agenda de Atendimentos** organiza os horários marcados da sua equipe, evitando choques de horário (*overbooking*) e enviando lembretes automáticos para clientes no WhatsApp. A cópia para o Google Agenda, quando a loja conecta a integração, acontece sozinha e não é necessária para marcar.

---

## 1. Onde Acessar no Painel

No menu lateral:
1. Acesse **Agenda** (ou **Agendamentos**).
2. Você pode visualizar a agenda em modo **Calendário Semanal/Diário** ou em formato de **Lista**.

---

## 2. Configurações Prévias

Antes de receber agendamentos:
1. **Cadastrar Profissionais:** Acesse **Equipe > Membros** e cadastre os colaboradores que atendem clientes.
2. **Definir Serviços e Durações:** Em **Catálogo > Serviços**, certifique-se de que os serviços possuem preço e duração em minutos configurados.
3. **Vincular Profissional ao Serviço:** No cadastro do serviço ou do profissional, indique quem está apto a realizar cada procedimento.

---

## 3. Como Criar um Novo Agendamento Manualmente

1. Na tela da Agenda, clique no botão **+ Novo Agendamento** (ou clique diretamente no horário livre da grade).
2. Preencha os detalhes:
   * **Cliente:** Selecione o cliente existente ou cadastre um novo informando nome e WhatsApp.
   * **Profissional:** Escolha o profissional que realizará o atendimento.
   * **Serviço:** Selecione o serviço desejado (o sistema calcula o horário de término automaticamente com base na duração).
   * **Data e Horário:** Escolha a data e hora de início.
   * **Observações Internas:** Anotações sobre preferências do cliente ou orientações para a equipe.
3. Clique em **Salvar Agendamento**.

---

## 4. Status do Agendamento e Notificações

Cada agendamento passa por um fluxo de status:
* **Aguardando confirmação da equipe:** Pré-agendamento ou solicitação de remarcação pendente de validação por um administrador ou pelo profissional atribuído. Enquanto estiver nesse status, o fluxo automático de confirmação no WhatsApp não é disparado ao cliente.
* **Reservado / Confirmado:** Agendamento garantido na grade. O cliente recebe confirmação no WhatsApp com data, hora e serviço (quando o fluxo de confirmação estiver ativo).
* **Check-in / Em Atendimento:** Profissional iniciou o procedimento ou cliente confirmou chegada.
* **Concluído:** Atendimento finalizado. O sistema pode encaminhar o cliente diretamente para o PDV para cobrança e pontuação de fidelidade. Instruções pós e convite para voltar (se configurados no serviço) saem pelos fluxos de automação.
* **Cancelado:** Horário liberado imediatamente; o cliente pode ser avisado pelo fluxo de cancelamento.

### Onde configurar as mensagens ao cliente

1. No menu lateral, abra **Automações > Fluxos** (veja o guia completo em [Automações e Fluxos em Canvas](../automacoes/fluxos-de-automacao.md)).
2. Lá você ativa, edita o gatilho, as condições e o template de WhatsApp de cada fluxo do ciclo de agendamentos (confirmação, lembrete, remarcação, cancelamento, instruções e pós-atendimento), e acompanha o histórico em **Automações > Execuções de Fluxos**.
3. Textos de **instruções antes/depois** e o **N dias do convite para voltar** ficam no cadastro de cada **Serviço** (Catálogo). O envio só ocorre se o fluxo correspondente estiver ativo e o texto/N dias estiver preenchido.

Alertas para a **equipe** (novo agendamento, agendamento aguardando confirmação, cancelamento, horário alterado) ficam em **Configurações → Central de Notificações**.

---

## 5. Exigir Confirmação da Equipe antes de Confirmar o Agendamento

Ideal para serviços ou situações em que o cliente (ou o Agente de IA) escolhe ou solicita uma remarcação, mas o **administrador ou profissional** precisa validar o horário antes da confirmação definitiva.

### Como configurar
1. Acesse **Catálogo > Serviços** e edite o serviço desejado.
2. No campo **Confirmação do agendamento**, selecione **Aguardando confirmação da equipe (Admin/Profissional)** e salve.
3. *(Opcional — Agente de IA)* Caso queira que apenas fluxos específicos (como remarcações ou atendimentos especiais) exijam aprovação mesmo em serviços de confirmação automática, oriente nas instruções do Agente de IA para exigir confirmação da equipe ao agendar ou remarcar.

### Como funciona na prática
1. **Solicitação do cliente / Agente de IA:** Quando o cliente agenda ou remarca, o horário entra na agenda com o status **Aguardando confirmação da equipe**. O fluxo automático de confirmação no WhatsApp fica retido, e o Agente de IA avisa o cliente que o horário foi solicitado e aguarda confirmação da equipe.
2. **Alerta para admin e profissional:** Os administradores/dono da empresa e o profissional atribuído recebem um alerta prioritário no **sino de notificações do painel** e via **Push no App Mobile**. Além disso, pendências de hoje e de datas futuras aparecem em destaque no **Calendário do Painel Web** e na **Home / Agenda do App Mobile**.
3. **Confirmação e notificação ao cliente:**
   * **No Painel Web:** Abra o agendamento no Calendário (ou na aba **Aguardando confirmação da equipe** em **Agendamentos**) e clique em **Confirmar horário**.
   * **No App Mobile:** Toque no alerta da Home ou filtre por pendentes na Agenda, abra o agendamento e toque em **Confirmar horário e notificar cliente**.
4. Ao confirmar, o status muda para **Reservado**, uma nota de confirmação é registrada na agenda e o cliente recebe automaticamente a mensagem de confirmação pelo WhatsApp por meio do fluxo configurado em **Automações > Fluxos** (veja [Automações e Fluxos em Canvas](../automacoes/fluxos-de-automacao.md)), caso o canal de WhatsApp e o fluxo de confirmação estejam ativos.
