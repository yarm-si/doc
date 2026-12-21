---
id: agendamentos-configuracao-da-agenda
title: "Como Configurar e Gerenciar a Agenda de Atendimentos"
slug: /agendamentos/configuracao-da-agenda
category: "Agenda & Agendamentos"
audience: [merchant, gestor, operador]
module_key: appointments
summary: "Como usar a Agenda no aplicativo: profissionais, serviços, novo agendamento, quantidade em reservas com capacidade, status, confirmação da equipe e calendário."
keywords: ["agenda", "agendamentos", "marcar horario", "profissionais", "calendario", "app", "capacidade", "aguardando confirmacao", "pre-agendamento"]
panel_path: "/company/{tenant}/appointments"
related_features: ["services", "team", "google_calendar", "whatsapp", "automations"]
updated_at: "2026-12-13"
---

# Como Configurar e Gerenciar a Agenda de Atendimentos

A **Agenda** organiza os horários da equipe e as reservas da loja. No atendimento clássico, evita dois clientes no mesmo profissional. Com **capacidade compartilhada**, o mesmo horário pode ter várias reservas até esgotar as vagas.

O dia a dia (criar, remarcar, check-in, confirmar) é no **aplicativo**, aba **Agenda**. O calendário do painel web continua listando os mesmos agendamentos.

Marcar horário **não depende** do Google Agenda. A cópia para o Google, se a loja conectar, acontece em segundo plano. Veja [Google Agenda](integracao-google-calendar.md).

---

## 1. Onde acessar

* **Aplicativo:** aba **Agenda** (visão do dia, da semana ou lista). O botão **+** abre **Novo agendamento**, **Novo evento**, **Bloquear horário**, links e Google Agenda.
* **Painel web:** menu **Agenda** / **Agendamentos** (calendário semanal/diário ou lista). Use para consulta; configuração de capacidade e janelas é no app.

---

## 2. Configurações prévias

1. **Unidade e expediente:** horário de funcionamento da loja (onboarding ou Configurações da unidade). Serviços sem profissional usam esse expediente.
2. **Profissionais:** **Equipe** no app (ou Gestão de membros no painel), com dias e horários de trabalho. Veja [Equipe e permissões](../configuracoes/equipe-e-permissoes.md).
3. **Serviços:** **Catálogo > Serviços**, com preço e duração. Vincule profissionais nos serviços 1 para 1. Veja [Cadastrar serviços](../catalogo/servicos.md).
4. **Dias e horários do serviço (opcional):** limite em quais dias o serviço pode ser marcado. Veja [Dias e horários, eventos e links](links-de-agendamento-e-eventos.md).
5. **Capacidade (opcional):** se várias pessoas podem ocupar o mesmo horário. Veja [Capacidade compartilhada](capacidade-compartilhada.md).

---

## 3. Criar um agendamento no aplicativo

1. Na **Agenda**, toque em **+** > **Novo agendamento** (ou no horário livre).
2. Preencha:
   * **Serviço:** o fim do horário é calculado pela duração.
   * **Quantidade:** aparece só em serviço **compartilhado** com máximo por reserva maior que 1 (ex.: 10 lugares). A lista de horários já considera essa quantidade.
   * **Unidade:** se o serviço existir em mais de uma.
   * **Cliente:** busque na base ou cadastre nome e WhatsApp na hora. Dependente, pet ou veículo, se o serviço pedir.
   * **Convidados (opcional):** depois de escolher o cliente, toque em **+ Convidado** para incluir mais pessoas no mesmo horário (casal, família, sócios). Busque na base ou cadastre nome e WhatsApp na hora. Veja [Convidados no agendamento](#convidados-no-agendamento).
   * **Profissional:** some quando o serviço **não exige profissional**.
   * **Data e horário:** só entram faixas livres (e com vagas, no modo compartilhado). Fora da janela do serviço, a equipe pode confirmar *Agendar mesmo assim?*.
   * **Observações** internas.
3. Salve.

No calendário, o cartão mostra cliente (com **+N** quando há convidados), serviço, horário e, se a quantidade for maior que 1, o selo de vagas (ex.: **10 lugares**). Várias reservas compartilhando o horário aparecem como cartões distintos no mesmo bloco.

### Convidados no agendamento

Um agendamento tem um **cliente titular** e pode ter **convidados**.

* **Titular:** fica com a venda, o pacote ou sessão usada, a comissão e a avaliação. Follow-up, pedido de avaliação e convite para voltar vão só para ele.
* **Convidados:** cada um recebe confirmação, lembrete, remarcação e cancelamento no próprio WhatsApp, com link próprio para **confirmar** e fazer **check-in**. O check-in de qualquer participante marca o agendamento como em atendimento.
* **Notificações por pessoa:** no detalhe do agendamento, o sino ao lado do convidado liga ou desliga as mensagens só para ele. Convidado sem WhatsApp não recebe mensagens automáticas.
* **Gerenciar depois de criado:** no app, abra o agendamento e use o bloco **Convidados** para adicionar, remover, chamar no WhatsApp ou **reenviar a confirmação**. No painel web, use **Adicionar convidado** no formulário e o quadro **Participantes** no detalhe.
* **Capacidade compartilhada:** cada participante ocupa uma vaga; a quantidade é ajustada automaticamente. No modo exclusivo, os convidados não consomem vaga extra.
* **Google Agenda:** convidados com e-mail aparecem como participantes do evento, sem que o Google envie convite (as mensagens saem pelos nossos fluxos). O arquivo de calendário (.ics) também lista os participantes.
* **Agente de IA e Copiloto:** entendem pedidos como "para mim e minha esposa" e incluem os convidados. Se um convidado pedir para cancelar, só ele sai do agendamento.

---

## 4. Status, calendário e notificações

Cada agendamento passa por:

* **Aguardando confirmação da equipe:** pré-reserva ou remarcação pendente. O fluxo automático de confirmação no WhatsApp **não** dispara ainda.
* **Reservado / Confirmado:** horário garantido. O cliente recebe WhatsApp se o fluxo de confirmação estiver ativo.
* **Check-in / Em atendimento:** chegada ou início.
* **Concluído:** pode seguir para o PDV. Instruções pós e convite para voltar saem pelos fluxos, se configurados no serviço.
* **Cancelado / Não compareceu:** vagas e horário do profissional são liberados na hora.

Pendências de confirmação aparecem na **Home** e nos filtros da Agenda do app, e no calendário do painel. Alertas da equipe: **Configurações → Central de notificações**.

### Mensagens ao cliente

1. No painel, **Automações > Fluxos** ([guia](../automacoes/fluxos-de-automacao.md)).
2. Ative gatilho, condições e template de WhatsApp (confirmação, lembrete, remarcação, cancelamento, instruções, pós).
3. Textos de instruções antes/depois e o “N dias para voltar” ficam no **serviço**. Só enviam se o fluxo estiver ativo.

---

## 5. Confirmação da equipe

Quando o serviço está em **Aguardando confirmação da equipe**:

1. Cliente ou Agente de IA solicita o horário; o status fica pendente.
2. Admin e profissional recebem alerta no app (push) e no sino do painel.
3. No **app**, abra o agendamento e toque em **Confirmar horário e notificar cliente**. No painel, use **Confirmar horário**.
4. O status vira **Reservado** e o WhatsApp de confirmação segue o fluxo, se estiver ligado.

---

## 6. Dúvidas frequentes

**Dois clientes no mesmo horário com o mesmo profissional.**  
No modo **exclusivo** isso é bloqueado. Para aula em grupo ou rodízio, configure [capacidade compartilhada](capacidade-compartilhada.md).

**O horário sumiu da lista.**  
Pode ser expediente, janela do serviço, antecedência mínima, deslocamento (domicílio), evento que bloqueia a agenda, ou falta de vagas no modo compartilhado.

**Como marco para mais de uma pessoa?**  
Escolha o cliente titular e adicione os demais em **+ Convidado**. Cada um recebe as mensagens no próprio WhatsApp.

**Preciso do Google para marcar?**  
Não. O Google só espelha o que já existe na plataforma.
