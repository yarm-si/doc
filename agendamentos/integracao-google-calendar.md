---
id: agendamentos-integracao-google-calendar
title: "Como Conectar a Agenda ao Google Calendar (Google Agenda)"
slug: /agendamentos/integracao-google-calendar
category: "Agenda & Agendamentos"
audience: [merchant, gestor]
module_key: integrations
summary: "Aprenda a sincronizar os agendamentos da sua empresa com o Google Calendar para visualizar atendimentos diretamente na agenda do seu smartphone."
keywords: ["google calendar", "google agenda", "integracao agenda", "sincronizar calendario", "oauth google", "agenda celular"]
panel_path: "/company/{tenant}/integrations"
related_features: ["appointments", "services", "team"]
updated_at: "2026-12-13"
---

# Como Conectar a Agenda ao Google Calendar (Google Agenda)

A integração com o **Google Calendar (Google Agenda)** copia, em segundo plano, os agendamentos já criados na plataforma para a conta Google, para acompanhar os compromissos pelo smartphone ou smartwatch.

Marcar, consultar e cancelar horário na agenda da plataforma não depende desta conexão. Se o Google estiver conectado, a cópia acontece sozinha.

---

## 1. Onde acessar

* **Aplicativo (agenda pessoal de cada profissional):** aba **Agenda > + > Google Agenda**. Eventos do Google bloqueiam horários daquele colaborador. Detalhes em [Dias e horários, eventos e links](links-de-agendamento-e-eventos.md).
* **Painel web (cópia dos agendamentos da loja):** **Configurações > Integrações** (ou **Hub de Conectores**) > card **Google Calendar**.

O restante deste artigo descreve a conexão pelo **painel**.

---

## 2. Passo a Passo para Conectar

1. No card do **Google Calendar**, clique em **Conectar com o Google**.
2. Uma janela segura da Google será aberta solicitando autorização.
3. Selecione a sua conta Google (Gmail ou Workspace da empresa).
4. Conceda as permissões de acesso ao calendário.
5. Após a confirmação, você será redirecionado de volta ao painel com o status **Conectado**.

---

## 3. Como Funciona a Sincronização

* **Sincronização em Tempo Real:** Assim que um novo agendamento é criado ou confirmado na plataforma (seja pela equipe ou pelo Agente de IA no WhatsApp), um evento correspondente é gerado no seu Google Calendar.
* **Detalhes no Evento:** O evento no Google Agenda inclui o nome do cliente, serviço a ser realizado, telefone para contato e observações.
* **Atualizações e Cancelamentos:** Se o horário for alterado ou cancelado no painel, o evento no Google Calendar é atualizado instantaneamente.
