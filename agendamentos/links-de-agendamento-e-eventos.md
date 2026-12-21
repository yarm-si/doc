---
id: agendamentos-links-e-eventos
title: "Dias e Horários do Serviço, Eventos da Agenda e Links de Agendamento"
slug: /agendamentos/links-e-eventos
category: "Agenda & Agendamentos"
audience: [merchant, gestor, operador]
module_key: appointments
summary: "No aplicativo: limite dias e horários de cada serviço, configure capacidade compartilhada, crie eventos e bloqueios, sincronize o Google Agenda pessoal e compartilhe links de agendamento."
keywords: ["janela de horário", "dias e horários do serviço", "evento", "bloquear horário", "agenda pessoal", "link de agendamento", "capacidade", "vagas", "app"]
panel_path: "/company/{tenant}/appointments"
related_features: ["services", "team", "google_calendar", "minisite"]
updated_at: "2026-12-13"
---

# Dias e Horários do Serviço, Eventos e Links de Agendamento

Tudo abaixo é no **aplicativo**, salvo onde o painel web for citado.

---

## 1. Dias e horários de cada serviço

Abra **Catálogo > Serviços > (serviço) > Dias e horários do serviço** e ligue **Limitar dias e horários**.

* Monte a grade semanal (ex.: **terça e sexta, 12h às 18h**). Use os atalhos *Comercial*, *Manhãs*, *Tardes* ou copie as faixas de um dia para os outros.
* Em **Horários por profissional**, defina horários próprios para quem atende diferente. Esses horários **substituem** os do serviço só para ele.
* O serviço **nunca** é oferecido fora do expediente: vale a **interseção** entre expediente do profissional (ou da unidade, se o serviço não exige profissional) e as faixas do serviço.
* Depois de salvar, a tela mostra os **próximos horários livres** reais.

A **equipe** ainda pode encaixar fora da janela: o app pergunta *"Agendar mesmo assim?"*. Clientes (links, WhatsApp e Agente de IA) sempre respeitam as janelas.

A **antecedência mínima** do serviço e o **tempo de deslocamento** (a domicílio) também entram na lista de horários.

### Capacidade nessa mesma tela

Na seção **Capacidade**, escolha **Exclusivo** ou **Compartilhado**, limite de vagas, máximo por reserva, rótulo e se **exige profissional**. Em cada faixa da grade você pode informar um **limite só daquele horário** (ex.: sexta à noite com mais lugares). Guia: [Capacidade compartilhada](capacidade-compartilhada.md).

---

## 2. Eventos e bloqueios na agenda

Na aba **Agenda**, toque em **+** e escolha **Novo evento** ou **Bloquear horário**.

* Título, dia, início e fim (ou *dia inteiro*), cor e local.
* **Repetição**: todo dia, dias úteis, toda semana, todo mês, com data final opcional. Ao editar ou excluir, escolha **só este**, **este e os próximos** ou **todos**.
* **Bloqueia minha agenda**: clientes e o Agente de IA não marcam nesse horário. Em serviço compartilhado **com profissional**, o bloqueio consome a capacidade daquele colaborador no intervalo.
* **Só eu**: os outros membros veem apenas "Ocupado".
* **Participantes**: a agenda deles também fica bloqueada.
* **Clientes**: vincule um ou mais contatos ao evento (ex.: reunião com sócios). O evento aparece no histórico de cada contato e, se ele tiver e-mail, como participante no Google Agenda.

Os eventos aparecem também no calendário do painel web.

---

## 3. Google Agenda pessoal

Em **Agenda > + > Google Agenda** (abre **Integrações > Google Agenda**), cada profissional conecta o próprio Google.

* Eventos do Google viram **"Ocupado"** (somente leitura) e bloqueiam horários. Eventos *Livre* e cancelados não bloqueiam. Dia inteiro bloqueia o dia (pode desligar).
* Eventos criados no app vão para o Google.
* A sincronização roda a cada 10 minutos; use **Sincronizar agora** para forçar.

A integração de **cópia dos agendamentos da loja** para uma conta Google da empresa é outro fluxo: [Conectar a Agenda ao Google Calendar](integracao-google-calendar.md).

---

## 4. Links de agendamento

Em **Agenda > + > Links de agendamento** (ou no serviço: **Link de agendamento**) crie:

| Tipo | Para quê |
|---|---|
| **Um serviço** | O cliente escolhe o horário de um serviço |
| **Vários serviços** | O cliente escolhe entre os serviços selecionados |
| **Minha agenda** | Reunião sem serviço do catálogo, com duração e horários próprios |

Cada link tem antecedência mínima, janela máxima (dias à frente), intervalo entre reuniões, confirmação manual opcional e campos extras (e-mail, observações).

**Convidados por agendamento:** defina quantas pessoas o cliente pode incluir além dele (0 desliga). Com o limite ligado, a página mostra **+ Adicionar convidado**; cada convidado informa nome e WhatsApp ou e-mail, e o contador indica quantos ainda cabem. A tela de confirmação lista todos e avisa que cada um recebe os lembretes. Em serviço compartilhado, cada convidado ocupa uma vaga.

Se o serviço for **compartilhado**, o link (e o Agente de IA) só oferece horários com vagas para a quantidade pedida. Sem profissional obrigatório, o cliente não escolhe colaborador.

Compartilhe pelo **endereço**, **QR Code** ou **Compartilhar**.

### No site ou minisite

* **Minisite:** no bloco *Agendamento online*, escolha o **Link de agendamento**.
* **Qualquer site:** copie o código em **Colocar no site** — botão em janela ou calendário na página.

### Proteções

Limite de tentativas por IP, campo anti-robô, tempo mínimo de preenchimento e até 3 pedidos por telefone/dia por link. Com **Confirmar cada pedido** ligado, o horário fica *Aguardando confirmação da equipe*.
