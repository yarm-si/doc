---
id: vendas-pdv-balcao
title: "Como Operar a Frente de Caixa (PDV Balcão)"
slug: /vendas/pdv-balcao
category: "Vendas & PDV"
audience: [merchant, operador, gestor]
module_key: null
summary: "Guia completo para realizar vendas na frente de caixa (PDV): busca rápida de itens, aplicação de cupons, identificação de cliente, pagamento e cálculo automático de fidelidade."
keywords: ["pdv", "frente de caixa", "registrar venda", "caixa", "formas de pagamento", "vender produto", "cupom no pdv"]
panel_path: "/company/{tenant}/sales/create"
related_features: ["products", "combos", "loyalty", "coupons"]
updated_at: "2026-11-13"
---

# Como Operar a Frente de Caixa (PDV Balcão)

O **PDV (Ponto de Venda / Frente de Caixa)** é projetado para ser rápido, intuitivo e com atalhos de teclado, permitindo registrar vendas de produtos, serviços e combos com agilidade na loja física.

---

## 1. Onde Acessar no Painel

No menu lateral:
1. Acesse **Vendas > PDV** (ou clique no atalho de teclado rápido `F2`).
2. A tela do PDV abrirá em tela cheia otimizada para computadores, tablets ou terminais touch.

---

## 2. Passo a Passo de uma Venda

```
1. Identificar Cliente (Opcional/Recomendado)
       ↓
2. Adicionar Itens (Produtos, Serviços ou Combos)
       ↓
3. Aplicar Descontos / Cupons / Cashback
       ↓
4. Escolher Forma de Pagamento e Finalizar
```

### Passo 1: Identificar o Cliente
* No topo da tela, busque o cliente pelo **Nome, Telefone ou CPF**.
* Se for um cliente novo, clique em **+ Novo Cliente** e digite apenas o WhatsApp e Nome para cadastrá-lo em segundos.
* *Vantagem de identificar:* Ao selecionar o cliente, o PDV exibe imediatamente os cartões de carimbos ativos e o saldo de cashback disponível para resgate.

### Passo 2: Adicionar Itens ao Carrinho
* **Por Código de Barras / Leitor:** Aponte o leitor de código de barras para o produto.
* **Por Busca Textual:** Digite o nome ou SKU do item no campo de busca.
* **Por Categorias / Grade Visual:** Clique nos cards de produtos, serviços ou combos na tela.
* Ajuste a quantidade ou aplique desconto por item se necessário.

### Passo 3: Aplicar Cupons ou Abater Cashback
* **Cupom de Desconto:** Digite o código do cupom promocional no campo correspondente para aplicar desconto percentual ou fixo.
* **Resgatar Cashback:** Se o cliente possuir saldo, selecione a opção **Usar Cashback** para abater do valor total.

### Passo 4: Pagamento e Finalização
1. Clique no botão **Finalizar Venda** (ou pressione `F4` / `Enter`).
2. Selecione a forma de pagamento:
   * **Dinheiro** (com cálculo automático de troco e entrada imediata no *Caixa Balcão*).
   * **PIX** (entrada imediata na conta bancária principal).
   * **Cartão de Débito** (pagamento à vista com entrada imediata como *Recebido* no financeiro).
   * **Cartão de Crédito** (abre o modal para escolher **À vista (1x)** ou **Parcelado (2x a 12x)**, ajustar o **1º vencimento** — preenchido com o prazo padrão da forma, editável — e editar o **valor da parcela** caso haja juros; gera lançamentos no financeiro).
   * **Boleto** (registro de pagamento por boleto bancário com entrada na conta bancária principal).
   * **Múltiplos Pagamentos** (ex: R$ 50 no PIX + R$ 150 no Cartão de Crédito em 3x).
3. Conclua a venda. O sistema:
   * Dá baixa no estoque automaticamente.
   * Credita os carimbos/pontos/cashback na conta do cliente.
   * Dispara o comprovante e aviso de fidelidade pelo WhatsApp.
