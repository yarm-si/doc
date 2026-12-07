---
id: vendas-gestao-de-contatos
title: "Como Gerenciar Contatos e a Base de Clientes"
slug: /vendas/gestao-de-contatos
category: "Vendas & PDV"
audience: [merchant, gestor, operador]
module_key: null
summary: "Como cadastrar contatos, visualizar histórico de compras e atendimentos, gerenciar saldos de fidelidade, aplicar etiquetas e bloquear contatos."
keywords: ["contatos", "clientes", "base de clientes", "crm", "historico do cliente", "bloquear contato", "tags"]
panel_path: "/company/{tenant}/contacts"
related_features: ["loyalty", "sales", "inbox", "whatsapp"]
updated_at: "2026-09-21"
---

# Como Gerenciar Contatos e a Base de Clientes

A base de **Contatos** é o CRM unificado da sua empresa na plataforma. Ela reúne dados cadastrais, histórico de atendimentos no WhatsApp, vendas realizadas, saldos de fidelidade e notas internas sobre o cliente.

---

## 1. Onde Acessar no Painel

No menu lateral, acesse **Contatos** (ou **Clientes**).

---

## 2. Visão da Ficha do Contato

Ao abrir o perfil de um cliente, você tem acesso a 4 áreas principais:

1. **Dados Pessoais:** Nome, WhatsApp, e-mail, CPF, data de nascimento e endereço.
2. **Saúde e Métricas do Contato:**
   * Total gasto na empresa (*LTV - Lifetime Value*).
   * Quantidade de pedidos/visitas.
   * Data da última compra e frequência média.
3. **Fidelidade & Benefícios:**
   * Saldo atual de Cashback e Pontos.
   * Cartelas de carimbos em andamento.
   * Nível de cliente (*Tier*) atual.
   * Link único da **Página de Fidelidade do Contato** (`/c/{nickname}/{token}`).
4. **Etiquetas (Tags):** Segmentação do cliente (ex: *Cliente Recorrente*, *Barbearia*, *Vegetariano*, *Spam*).

---

## 3. Gestão e Controle de Acesso (Bloqueio / Spam)

* **Bloquear Contato:** Se um número enviar mensagens impróprias ou for identificado como spam, você pode marcar a opção **Bloquear Contato** na ficha.
* Contatos bloqueados não conseguem abrir novos atendimentos na Caixa de Entrada e têm mensagens filtradas automaticamente.
