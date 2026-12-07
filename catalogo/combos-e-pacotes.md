---
id: catalogo-combos-e-pacotes
title: "Como Criar Combos e Pacotes Híbridos (Produtos + Serviços)"
slug: /catalogo/combos-e-pacotes
category: "Catálogo & Estoque"
audience: [merchant, gestor, operador]
module_key: null
summary: "Aprenda a montar kits e combos unindo produtos e serviços em uma única oferta com preço promocional, estoque, Saldo de Agenda e uso no PDV."
keywords: ["combos", "pacotes", "kits", "produto e servico", "vender combo", "combo no pdv", "bundle", "saldo de agenda"]
panel_path: "/company/{tenant}/catalogo/combos"
related_features: ["products", "services", "sales", "appointments"]
updated_at: "2026-11-09"
---

# Como Criar Combos e Pacotes Híbridos (Produtos + Serviços)

O módulo de **Combos** permite criar ofertas que combinam produtos e/ou serviços em um único pacote com preço especial (ex: *Corte + Pomada* ou *Pacote 4 cortes*).

---

## 1. Onde Acessar no Painel

No menu lateral:
1. Acesse **Catálogo → Combos**.
2. Clique em **Novo Combo** — o cadastro abre em **slide-over** (não em página separada).

---

## 2. Criando um Combo

1. **Dados do Combo**
   * **Nome** e opcionalmente descrição (campo Promover + Assistente de IA quando disponível).
   * **Tipo de preço:** soma dos itens, preço fixo, percentual de desconto ou grátis.
   * **Imagens** e **lojas** (todas ou selecionadas).
2. **Itens (linhas)**
   * **Produto:** SKU + quantidade.
   * **Serviço:** serviço + quantidade.
   * Em linhas de **serviço**, ative **Saldo de Agenda** quando a venda deve gerar sessões para o cliente agendar depois (ex.: pacote de 4 cortes → quantidade 4 com saldo ligado).
3. Salve e deixe o combo **ativo** para aparecer no PDV, agente e Mini Site.

---

## 3. O que Acontece ao Vender um Combo no PDV?

Na aba **Combos** do PDV:
* O cliente paga o valor único do pacote (uma linha no carrinho).
* **Estoque:** produtos físicos são debitados.
* **Saldo de Agenda:** se a linha de serviço tiver o flag, o cliente recebe sessões; o hub do contato mostra os saldos restantes.
* **Encomenda:** para retirada futura de produtos do combo, use o fluxo de **Encomenda** (não confundir com agendar serviço).
* **Abrir agendamento:** abre o slide-over da agenda já com cliente/serviço (e profissional se houver), consumindo saldo automaticamente quando existir.

---

## 4. Agendando com Saldo

Na agenda, ao escolher cliente + serviço com saldo disponível:
* Um banner **Saldo de Agendamentos** aparece (com link **Ir para venda**).
* Ao confirmar o horário, 1 sessão é reservada.
* Cancelar o horário devolve a sessão ao saldo.

---

## 5. Contato e agentes

* No **detalhe do contato**, a seção **Saldos de Agenda** lista sessões disponíveis/reservadas por serviço.
* O agente da loja responde pacotes com `list_combos` e sessões restantes com `contact_session_credits`.
* O Copilot usa `list_combos` e `get_contact_session_credits`.

---

## 6. Pacotes antigos de serviço

Pacotes criados como serviço com “é pacote” estão **depreciados**. Novos kits devem ser Combos.
