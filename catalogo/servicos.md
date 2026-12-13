---
id: catalogo-servicos
title: "Como Cadastrar Serviços e Configurar Duração"
slug: /catalogo/servicos
category: "Catálogo & Estoque"
audience: [merchant, gestor, operador]
module_key: null
summary: "Como cadastrar serviços no aplicativo: duração, preço, profissionais, confirmação, modalidade de atendimento e capacidade compartilhada para várias reservas no mesmo horário."
keywords: ["servicos", "cadastro de servicos", "duracao do servico", "preco do servico", "agendamento", "profissionais", "confirmacao da equipe", "capacidade", "rodizio", "app"]
panel_path: "/company/{tenant}/services"
related_features: ["appointments", "combos", "promotions", "automations"]
updated_at: "2026-12-13"
---

# Como Cadastrar Serviços e Configurar Duração

O cadastro de **Serviços** é a base para atendimentos com hora marcada (salão, clínica, oficina, consultoria) e também para reservas com **várias pessoas no mesmo horário** (rodízio, aula em grupo avulsa, evento).

A configuração completa (incluindo capacidade e dias/horários) é feita no **aplicativo**. O painel web ainda lista serviços e agenda, mas o fluxo descrito aqui é o do app.

---

## 1. Onde acessar no aplicativo

1. Abra **Catálogo**.
2. Toque em **Serviços**.
3. Você vê nome, duração na agenda, preço e se o serviço está ativo.

---

## 2. Cadastrar um serviço

1. Toque em **+** (novo serviço).
2. Preencha:
   * **Nome:** ex. *Corte masculino*, *Consulta*, *Rodízio*.
   * **Categoria.**
   * **Preço.**
   * **Duração:** tempo que a reserva ocupa na agenda (`30 min`, `1h`, `2h`). No rodízio, use o tempo médio da mesa.
   * **Descrição** e fotos (opcional).
3. **Confirmação do agendamento:**
   * **Confirmar automaticamente (Reservado):** o horário entra confirmado.
   * **Aguardando confirmação da equipe:** o cliente ou o Agente de IA solicita; um admin ou o profissional confirma no app.
   * **Aguardando confirmação do cliente** ou **Aguardando pagamento**, conforme a operação.
4. **Profissionais:** quem pode realizar o serviço. Obrigatório quando o serviço **exige profissional** (padrão). Para rodízio/evento sem profissional, veja a seção de capacidade.
5. Modalidade: presencial, a domicílio e/ou online (com taxa, tempo de deslocamento ou link de reunião, se houver).
6. Salve.

Você também pode **importar** uma lista ou foto de tabela de serviços pelo fluxo de importação do Catálogo; depois ajuste duração e capacidade.

---

## 3. Dias, horários e capacidade

No serviço salvo, abra **Dias e horários do serviço**.

### Grade semanal

Ligue **Limitar dias e horários** para o serviço só ser oferecido em certos dias (ex.: terça e sexta, 12h–18h). Horários por profissional **substituem** a grade do serviço só para aquele colaborador. Detalhes em [Dias e horários, eventos e links](../agendamentos/links-de-agendamento-e-eventos.md).

### Capacidade (várias reservas no mesmo horário)

Na seção **Capacidade**:

* **Exclusivo (1 por horário):** padrão. Um cliente por intervalo na agenda do profissional.
* **Compartilhado (capacidade):** várias reservas no mesmo horário até o limite de vagas.

Com o modo compartilhado, informe **capacidade máxima**, **máximo por reserva**, **rótulo** (*lugares*, *vagas*) e se **exige profissional**.

Guia completo, exemplos (rodízio, aula avulsa) e o que ainda não entra (estadia de vários dias, matrícula mensal): [Capacidade compartilhada](../agendamentos/capacidade-compartilhada.md).

---

## 4. Como isso aparece na agenda e no WhatsApp

* A **duração** define o fim do horário e o tamanho do bloco no calendário.
* Em serviço **exclusivo**, um agendamento ocupa o profissional naquele intervalo.
* Em serviço **compartilhado**, cada reserva informa uma **quantidade**; o horário some da lista quando não restam vagas suficientes.
* O **Agente de IA** no WhatsApp lê nome, preço, duração e vagas para oferecer horários. Se o serviço não exige profissional, ele agenda sem escolher colaborador.

---

## 5. Dúvidas frequentes

**Alterei a duração e os agendamentos antigos não mudaram.**  
Duração nova vale para **novos** horários. Remarque os já criados se precisar.

**O cliente não vê o serviço no link / WhatsApp.**  
Confira se o serviço está **ativo**, com duração, e se o agendamento online está liberado para ele.

**Preciso de profissional para todo serviço?**  
Não. Em **Dias e horários > Capacidade**, desligue **Exige profissional** para reservas da unidade (rodízio, turno de evento).
