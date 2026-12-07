---
id: fidelidade-programa-de-cashback
title: "Como Configurar e Operar o Programa de Cashback"
slug: /fidelidade/programa-de-cashback
category: "Fidelidade & Retenção"
audience: [merchant, gestor, operador]
module_key: loyalty
summary: "Guia para ativar o programa de cashback, definir percentuais de retorno sobre compras, prazos de validade e como resgatar saldos no caixa."
keywords: ["cashback", "dinheiro de volta", "desconto na proxima compra", "fidelidade cashback", "saldo de cashback", "resgate cashback"]
panel_path: "/company/{tenant}/loyalty/cashback"
related_features: ["loyalty_pos", "sales", "loyalty_portal"]
updated_at: "2026-09-21"
---

# Como Configurar e Operar o Programa de Cashback

O **Cashback** (dinheiro de volta) incentiva compras recorrentes ao devolver uma porcentagem do valor gasto para ser utilizado como desconto na próxima visita do cliente à sua loja.

---

## 1. Onde Acessar no Painel

No menu lateral:
1. Acesse **Marketing > Fidelidade > Cashback**.
2. Você verá as configurações do programa, estatísticas de cashback acumulado e resgatado.

---

## 2. Configurando o Programa de Cashback

1. **Ativar o Programa:** Marque a opção **Ativar Cashback**.
2. **Percentual Padrão de Cashback:** Defina a porcentagem do valor da compra que retornará como saldo (ex: `5%` ou `10%`).
   * *Exemplo:* Em uma compra de R$ 100,00 com cashback de 5%, o cliente ganha R$ 5,00 de saldo para a próxima compra.
3. **Validade do Saldo (Dias):** Defina quantos dias o saldo fica disponível antes de expirar (ex: 30, 60, 90 dias ou sem expiração).
4. **Valor Mínimo de Compra para Resgate:** Se desejar, configure um valor mínimo de compra para que o cliente possa abater o saldo.
5. **Limite Máximo de Abatimento por Venda:** (Opcional) Limite de percentual da compra que pode ser pago com cashback (ex: abater no máximo 50% do total da compra).
6. Clique em **Salvar Configurações**.

---

## 3. Como Funciona a Operação no Caixa

### 1. Acumulando Cashback em uma Compra
* No **PDV**, adicione os produtos ou serviços e identifique o cliente pelo telefone ou CPF.
* Ao finalizar a venda, o sistema calcula o percentual configurado e adiciona o crédito automaticamente ao saldo do cliente.
* O cliente recebe uma notificação no WhatsApp informando o valor creditado e a data de validade.

### 2. Resgatando o Saldo de Cashback
* Quando o cliente retornar à loja para uma nova compra:
* No **PDV**, ao selecionar o cliente, o painel exibirá o alerta: `Saldo de Cashback Disponível: R$ XX,XX`.
* O operador de caixa pode optar por aplicar o abatimento total ou parcial no valor final da compra.

---

## 4. Dúvidas Frequentes (FAQ)

### Posso dar cashback em compras feitas fora do PDV?
* Sim. Pelo **PDV Fidelidade** (`Fidelidade > PDV`), você pode registrar uma pontuação avulsa digitando o valor pago pelo cliente, creditando o cashback correspondente.

### O cliente pode transferir o saldo de cashback para PIX ou conta bancária?
* Não. O cashback gerado pela plataforma é um crédito exclusivo para consumo interno na sua loja (*store credit*).
