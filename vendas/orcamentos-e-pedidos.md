---
id: vendas-orcamentos-e-pedidos
title: "Como Criar e Gerenciar Orçamentos, Pedidos e Encomendas"
slug: /vendas/orcamentos-e-pedidos
category: "Vendas & PDV"
audience: [merchant, operador, gestor]
module_key: null
summary: "Guia completo sobre emissão de orçamentos e pedidos de encomendas: prazos de validade, modalidades de entrega ou retirada, conversão em venda no PDV e envio de propostas pelo WhatsApp."
keywords: ["orçamentos", "pedidos", "encomendas", "quotes", "proposta comercial", "converter orçamento em venda", "retirada", "entrega"]
panel_path: "/company/{tenant}/sales"
related_features: ["sales", "pdv", "whatsapp", "catalog"]
updated_at: "2026-11-13"
---

# Como Criar e Gerenciar Orçamentos, Pedidos e Encomendas

Além das vendas instantâneas de balcão no PDV, a plataforma oferece uma gestão completa de **Orçamentos (Propostas Comerciais)** e **Pedidos de Encomenda** (com data prevista de retirada ou entrega). Este recurso é ideal para empresas que trabalham sob encomenda, personalização, festas, serviços de médio porte ou cotações prévias.

---

## 1. Pré-requisitos

* Produtos e/ou Serviços cadastrados no **Catálogo**.
* Cliente cadastrado ou número de WhatsApp para envio da proposta.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse o menu **Vendas**.
2. Clique em **Orçamentos & Pedidos** (ou acesse a listagem de **Vendas** filtrando por tipo `Orçamento`).
3. Você verá o painel com as propostas emitidas, status de validade e pedidos em produção.

---

## 3. Modalidades e Ciclo de Vida

O sistema trata cada documento comercial sob duas perspectivas unificadas:

### 1. Tipo de Documento (`SalesKind`)
* **Orçamento (`Quote`):** Uma cotação com data limite de validade. Não gera baixa de estoque nem lançamento financeiro até ser aprovado.
* **Venda / Pedido (`Sale`):** Venda confirmada, com desfecho financeiro (`Paga` ou `A Pagar`).

### 2. Modalidade de Atendimento (`FulfillmentType`)
* **Pronta Entrega (`Immediate`):** Retirada ou consumo no ato da compra.
* **Retirada Programada (`Pickup`):** O cliente busca na loja em uma data futura estipulada (ideal para encomendas, bolos, presentes montados).
* **Entrega Programada (`Delivery`):** Envio para o endereço do cliente em data e horário agendados.

---

## 4. Passo a Passo Prático

### Como Criar um Novo Orçamento Comercial

1. Acesse **Vendas > Orçamentos** e clique no botão **+ Novo Orçamento**.
2. **Identificação do Cliente:** Selecione o cliente existente ou cadastre o contato informando Nome e WhatsApp.
3. **Modalidade e Prazos:**
   * Selecione se o pedido será `Pronta Entrega`, `Retirada (Pickup)` ou `Entrega (Delivery)`.
   * Defina a **Data de Validade da Proposta** (ex: *Válido por 7 dias*).
   * Se for encomenda, informe a **Data e Hora Prevista de Retirada/Entrega**.
4. **Adicionar Itens:**
   * Inclua produtos, serviços ou combos personalizados.
   * Ajuste quantidades, valores unitários e adicione descontos pontuais se necessário.
5. **Observações e Condições:** Escreva notas para o cliente (ex: *Sinal de 50% no pedido e 50% na retirada*).
6. Clique em **Salvar e Gerar Proposta**.

---

### Como Enviar a Proposta pelo WhatsApp do Cliente

1. Após salvar o orçamento, clique no botão **Enviar pelo WhatsApp** no cabeçalho ou na listagem.
2. O sistema formata automaticamente uma mensagem profissional contendo:
   * Resumo dos itens e valores unitários.
   * Total do orçamento com descontos aplicados.
   * Prazo de validade.
   * Link para o cliente visualizar a proposta online.
3. O envio é realizado instantaneamente pelo canal oficial de WhatsApp conectado à sua empresa.

---

### Como Converter um Orçamento Aprovado em Venda no PDV

Quando o cliente aprovar o orçamento:
1. Localize o orçamento na listagem e clique em **Aprovar & Faturar** (ou abra o PDV e digite o número do orçamento).
2. O sistema carrega todos os itens diretamente no carrinho da Frente de Caixa.
3. O operador seleciona a forma de pagamento (Dinheiro, PIX, Cartão de Débito ou Cartão de Crédito — podendo informar à vista/parcelado, 1º vencimento e valor da parcela com juros) e finaliza a transação.
4. O orçamento original é marcado como **Convertido**, o estoque dos produtos é baixado e o financeiro é atualizado no mesmo instante (entradas imediatas como *Recebido* e parcelas de crédito como *A Receber*). Nas vendas em aberto, a ação **Registrar pagamento** na listagem também oferece os mesmos campos de parcelamento.

---

## 5. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### O que acontece se a data de validade do orçamento expirar?
O status do orçamento muda automaticamente para **Expirado** (`Expired`). O operador pode reabrir o orçamento, prorrogar a data de validade ou atualizar os preços com base nos valores vigentes no catálogo antes de reenviar ao cliente.

### A criação de um orçamento reserva os produtos no estoque?
Não. Orçamentos em aberto não bloqueiam itens do estoque para evitar travamento de produtos em propostas que não venham a ser fechadas. A baixa efetiva do estoque ocorre quando o orçamento é aprovado e transformado em venda/pedido.
