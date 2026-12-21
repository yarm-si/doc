---
id: agendamentos-capacidade-compartilhada
title: "Como Configurar Capacidade Compartilhada (Várias Reservas no Mesmo Horário)"
slug: /agendamentos/capacidade-compartilhada
category: "Agenda & Agendamentos"
audience: [merchant, gestor, operador]
module_key: appointments
summary: "Permite várias reservas no mesmo horário até um limite de vagas: rodízio de pizza, aulas em grupo avulsas, oficinas e eventos. Explica como configurar o serviço no app, como a quantidade entra no agendamento e o que ainda não é suportado."
keywords: ["capacidade", "vagas", "lugares", "rodizio", "aula em grupo", "varios agendamentos", "mesmo horario", "party size", "quantidade", "reserva para grupo"]
panel_path: "/company/{tenant}/appointments"
related_features: ["services", "appointments", "team", "whatsapp"]
updated_at: "2026-12-13"
---

# Como Configurar Capacidade Compartilhada (Várias Reservas no Mesmo Horário)

Por padrão, cada horário da agenda é **exclusivo**: um cliente por profissional naquele intervalo. Com **capacidade compartilhada**, o mesmo horário aceita várias reservas até esgotar as **vagas** (lugares, pessoas ou vagas da turma avulsa).

Use no **aplicativo**. A configuração fica no serviço, em **Dias e horários**.

---

## 1. Quando usar (e quando não usar)

| Modelo | Como configurar | Exemplo |
|---|---|---|
| Atendimento 1 para 1 (padrão) | **Exclusivo (1 por horário)** e **Exige profissional** ligado | Corte, consulta, sessão individual |
| Rodízio, restaurante, evento por turno | **Compartilhado**, **Exige profissional** desligado | Reserva de 10 pessoas às 19h |
| Aula em grupo avulsa (drop-in) | **Compartilhado**, **Exige profissional** ligado, capacidade = vagas da aula | Yoga com 10 vagas e um instrutor |
| Profissional atendendo mais de um cliente ao mesmo tempo | **Compartilhado**, exige profissional, capacidade 2+ | Clínica ou pet shop com 2 atendimentos simultâneos |

**Não cobre nesta versão:** estadia de vários dias (hotel/creche com check-in e check-out), vários pets/pessoas nomeados na mesma reserva, nem matrícula mensal em turma fixa (terça e quinta das 18h às 20h com mensalidade). Para isso, continue usando um agendamento por dia/pessoa ou fale com o suporte sobre o roadmap.

---

## 2. Pré-requisitos

1. Serviço cadastrado em **Catálogo > Serviços**, com **nome**, **preço** e **duração** (a duração é o tempo que cada reserva ocupa — no rodízio, use o tempo médio da mesa, por exemplo 120 min).
2. **Horário de funcionamento da unidade** preenchido (Configurações da loja / unidade), principalmente se o serviço **não** exigir profissional: os horários livres saem da interseção entre o expediente da unidade e os dias/horários do serviço.
3. Se **Exige profissional** estiver ligado: vincule ao menos um profissional no cadastro do serviço e mantenha o expediente dele em **Equipe**.

---

## 3. Onde configurar no aplicativo

1. Abra **Catálogo > Serviços**.
2. Toque no serviço.
3. Abra **Dias e horários do serviço**.
4. Na seção **Capacidade**, escolha o modo e os limites.
5. (Opcional) Ligue **Limitar dias e horários** para a grade semanal.
6. Salve. A tela mostra os **próximos horários livres** já com a capacidade aplicada.

No painel web, a operação do dia a dia da agenda continua disponível; **criar e ajustar capacidade compartilhada** é feito no app.

---

## 4. Campos de capacidade

* **Exclusivo (1 por horário):** comportamento clássico. Um agendamento ocupa o profissional (ou o slot) por inteiro.
* **Compartilhado (capacidade):** várias reservas no mesmo intervalo, somando a **quantidade** de cada uma até o limite.
* **Capacidade máxima:** total de vagas naquele horário (ex.: 60 lugares, 10 vagas na aula).
* **Máximo por reserva:** teto de uma única reserva (ex.: no máximo 12 pessoas por mesa). Se ficar em branco, vale a capacidade máxima.
* **Rótulo das vagas:** texto exibido na agenda (ex.: *lugares*, *vagas*, *pessoas*).
* **Exige profissional:**
  * **Ligado:** cada reserva pode ir para um profissional; a capacidade é por profissional naquele horário (aula com instrutor, dois clientes simultâneos).
  * **Desligado:** a reserva é da **unidade/serviço**, sem escolher profissional (rodízio, evento, oficina por turno).

### Capacidade diferente em alguns dias

Nas faixas de **Horários do serviço** (e nas faixas por profissional), você pode informar um **limite só daquela faixa** (capacidade da sexta à noite maior que a da terça). Se a faixa não tiver limite próprio, vale a **capacidade máxima** do serviço.

---

## 5. Como funciona no agendamento e no calendário

### Criar reserva no app

1. Na aba **Agenda**, toque em **+** > **Novo agendamento**.
2. Escolha o **serviço**. Se ele for compartilhado e o máximo por reserva for maior que 1, aparece **Quantidade** (com o rótulo que você cadastrou).
3. Informe quantas vagas essa reserva consome (ex.: 10 pessoas).
4. Escolha data. Só aparecem horários com vagas suficientes para essa quantidade. Cada horário pode mostrar quantas vagas ainda restam.
5. Se o serviço **não exige profissional**, o seletor de profissional some.
6. Salve. O calendário mostra o agendamento com o cliente e, quando a quantidade for maior que 1, um selo do tipo **10 lugares**.

A equipe ainda pode encaixar fora da janela de dias/horários (o app pergunta *Agendar mesmo assim?*). A **capacidade** continua valendo: não é possível ultrapassar o limite de vagas.

### Calendário e lista

* Vários cartões podem ocupar o **mesmo horário**.
* Sem profissional, o cartão não exige avatar de colaborador.
* Cancelar ou remarcar **libera** as vagas na hora.

### Link público, minisite e WhatsApp (Agente de IA)

* O cliente (ou o agente) informa quantas pessoas/lugares.
* Só entram horários com capacidade restante.
* Se o serviço não exige profissional, o agente agenda sem escolher colaborador.
* Dois pedidos ao mesmo tempo não furam o limite: o segundo recebe que não há vagas suficientes.

**Convidados:** quando o agendamento tem convidados (casal, família), cada participante conta como uma vaga. A quantidade nunca fica abaixo do número de pessoas, e o link público só aceita convidados até o limite definido no link. Veja [Convidados no agendamento](configuracao-da-agenda.md#convidados-no-agendamento).

---

## 6. Exemplos práticos

### Rodízio de pizza (reserva para 10 pessoas hoje)

1. Serviço *Rodízio* com duração 120 min.
2. **Compartilhado**, capacidade 60, máximo por reserva 12, rótulo *lugares*, **Exige profissional** desligado.
3. (Opcional) Limite terça 18h–22h com capacidade 40 e sexta 18h–23h com 80.
4. Na Agenda: serviço Rodízio, quantidade 10, data de hoje, horário com 10+ lugares livres.

### Aula avulsa com instrutor

1. Serviço *Yoga* 60 min, profissionais = instrutores.
2. **Compartilhado**, capacidade 10, máximo por reserva 1, **Exige profissional** ligado.
3. Dez alunos podem marcar 9h com o mesmo instrutor; o 11º não encontra vaga nesse horário.

---

## 7. Dúvidas frequentes

**O segundo agendamento no mesmo horário deu “horário ocupado”.**  
O serviço ainda está em **Exclusivo**. Mude para **Compartilhado** em **Dias e horários do serviço**.

**Não aparece quantidade no novo agendamento.**  
Quantidade só aparece se o modo for compartilhado e o máximo por reserva for maior que 1.

**Não consigo salvar o serviço sem profissional.**  
Desligue **Exige profissional** na capacidade. Serviços exclusivos 1 para 1 continuam pedindo ao menos um profissional.

**O horário some da lista mesmo com mesas vazias.**  
A quantidade pedida é maior do que as vagas restantes naquele intervalo, ou a faixa daquele dia tem um limite menor (capacidade da faixa).

**Posso hospedar dois pets de segunda a quarta numa única reserva?**  
Não nesta versão. Faça um agendamento por pet e por dia, ou aguarde o recurso de estadia.

**A escolinha com mensalidade nas terças e quintas entra aqui?**  
Não. Capacidade compartilhada é para **aula avulsa** (vaga naquele horário). Matrícula em turma com cobrança mensal é outro fluxo.

---

## 8. Artigos relacionados

* [Como Cadastrar Serviços e Configurar Duração](../catalogo/servicos.md)
* [Como Configurar e Gerenciar a Agenda de Atendimentos](configuracao-da-agenda.md)
* [Dias e Horários do Serviço, Eventos e Links de Agendamento](links-de-agendamento-e-eventos.md)
