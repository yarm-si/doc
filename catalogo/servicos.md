---
id: catalogo-servicos
title: "Como Cadastrar Serviços e Configurar Duração"
slug: /catalogo/servicos
category: "Catálogo & Estoque"
audience: [merchant, gestor, operador]
module_key: null
summary: "Como cadastrar serviços oferecidos pela sua empresa, definir tempo estimado de duração, valores, profissionais habilitados e disponibilidade para agendamento."
keywords: ["servicos", "cadastro de servicos", "duracao do servico", "preco do servico", "agendamento", "profissionais", "confirmacao da equipe", "aprovacao de agendamento"]
panel_path: "/company/{tenant}/services"
related_features: ["appointments", "combos", "promotions", "automations"]
updated_at: "2026-12-07"
---

# Como Cadastrar Serviços e Configurar Duração

O cadastro de **Serviços** é a base para empresas que realizam atendimentos com hora marcada (como salões de beleza, barbearias, clínicas, consultorias e oficinas).

---

## 1. Onde Acessar no Painel

No menu lateral:
1. Acesse **Catálogo > Serviços** (ou **Serviços**).
2. Você verá a lista de serviços cadastrados com tempo de duração e valores.

---

## 2. Passo a Passo para Cadastrar um Serviço

1. Clique em **+ Novo Serviço**.
2. Preencha os campos obrigatórios:
   * **Nome do Serviço:** Ex: *Corte Masculino Degradê*, *Manicure Completa*, *Consulta Avaliativa*.
   * **Categoria do Serviço:** Ex: *Cabelo*, *Unhas*, *Estética*.
   * **Preço Padrão:** Valor cobrado pelo atendimento (ex: `R$ 50,00`).
   * **Duração Estimada (em minutos):** Tempo que o atendimento ocupa na agenda (ex: `30 min`, `45 min`, `60 min`).
   * **Descrição:** Explicação sobre o procedimento e o que está incluso.
3. **Confirmação do agendamento (Regra de Aprovação):**
   * **Confirmar automaticamente (Reservado):** Padrão. O horário entra confirmado na grade imediatamente.
   * **Aguardando confirmação da equipe (Admin/Profissional):** Recomendado quando você precisa validar a disponibilidade antes de confirmar com o cliente. Agendamentos e remarcações criados pelo cliente ou pelo Agente de IA ficam pendentes até que um administrador ou o profissional confirme o horário.
   * **Aguardando confirmação do cliente:** O horário aguarda o cliente confirmar presença.
   * **Aguardando pagamento:** O horário aguarda a confirmação do pagamento.
4. **Vincular Profissionais:**
   * Selecione quais membros da equipe estão habilitados para executar este serviço.
5. Clique em **Salvar Serviço**.

---

## 3. Integração com Agenda e WhatsApp

* **Cálculo de Encaixe na Agenda:** Ao realizar um agendamento (manual ou via IA), o sistema usa a duração cadastrada para reservar o intervalo exato na grade de horários do profissional.
* **Agendamento Inteligente via IA:** O Agente de IA consulta os serviços, preços e durações para propor os melhores horários livres para o cliente no WhatsApp.
* **Pré-reserva com Confirmação da Equipe:** Quando o serviço está configurado como **Aguardando confirmação da equipe (Admin/Profissional)**, o Agente de IA informa ao cliente que o horário foi solicitado e que a equipe confirmará em breve. O envio da mensagem automática de confirmação no WhatsApp só acontece pelo fluxo configurado em **Automações > Fluxos** (veja [Automações e Fluxos em Canvas](../automacoes/fluxos-de-automacao.md)) depois que a equipe clicar em **Confirmar horário**.
