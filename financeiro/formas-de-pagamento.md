---
id: financeiro-formas-de-pagamento
title: "Como Configurar Formas de Pagamento e Taxas de Operação"
slug: /financeiro/formas-de-pagamento
category: "Financeiro"
audience: [merchant, gestor, admin]
module_key: null
summary: "Guia prático para cadastrar e gerenciar formas de pagamento na plataforma (Dinheiro, PIX, Cartão de Débito e Cartão de Crédito), definir parcelamento, prazo padrão de recebimento e disponibilidade."
keywords: ["formas de pagamento", "métodos de pagamento", "pix", "cartão de débito", "cartão de crédito", "parcelamento", "maquininha", "pdv formas de pagamento"]
panel_path: "/company/{tenant}/finance/formas-de-pagamento"
related_features: ["sales", "pos", "finance", "transactions"]
updated_at: "2026-11-13"
---

# Como Configurar Formas de Pagamento e Taxas de Operação

As **Formas de Pagamento** definem as opções que seus operadores e caixas podem selecionar ao fechar uma venda no PDV ou registrar uma movimentação financeira. Você pode ativar ou desativar métodos, definir nomes personalizados para maquininhas e registrar as taxas cobradas pelos intermediadores de pagamento.

---

## 1. Pré-requisitos

* Acesso com perfil de `Admin`, `Gestor` ou `Proprietário` da empresa.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse o menu **Financeiro**.
2. Clique em **Formas de Pagamento** (`/finance/formas-de-pagamento`).
3. Você verá a lista de formas de pagamento padrão já configuradas para o seu negócio (**Dinheiro**, **PIX**, **Cartão de Débito** e **Cartão de Crédito** ativas por padrão, e **Boleto** cadastrado como inativo por padrão para ativação sob demanda), além de outras que você cadastrar.

---

## 3. Passo a Passo Prático

### Como Cadastrar uma Nova Forma de Pagamento

1. Na listagem de **Formas de Pagamento**, clique em **+ Nova Forma de Pagamento**.
2. Preencha os campos:
   * **Nome:** O nome exibido na tela do caixa (ex: *Cartão de Crédito - Maquininha Stone*, *Vale Refeição*, *Boleto*).
   * **Ícone:** Escolha um ícone representativo para facilitar o reconhecimento visual rápido no PDV.
   * **Recebimento (Entradas / Vendas / PDV):** Habilita esta forma para vendas no PDV, recebimentos e entradas financeiras.
   * **Saída (Pagamentos / Despesas):** Habilita esta forma para pagamento de contas e despesas.
   * **Cartão de Crédito / Parcelável:** Quando ativado, ao selecionar essa forma em uma venda, o operador poderá escolher **À vista (1x)** ou **Parcelado (2x a 12x)**, definir o **1º vencimento** e editar o **valor da parcela** caso haja juros.
   * **Prazo padrão de recebimento (dias):** Define a previsão padrão da primeira parcela/recebimento (ex: `0` para Dinheiro, PIX e Cartão de Débito; `30` para Cartão de Crédito).
   * **Calcular troco?:** Habilita a calculadora de troco no PDV (usado normalmente para *Dinheiro*).
   * **Ativo:** Marque como ativo para que a opção apareça nas telas de venda e financeiro.
3. Clique em **Salvar**.

---

### Como Desativar ou Reordenar Formas de Pagamento

* Para ocultar temporariamente uma forma de pagamento no PDV (por exemplo, quando uma maquininha estiver em manutenção):
  1. Localize a forma na tabela.
  2. Alterne o interruptor da coluna **Ativo** para desligado.
  3. A opção deixará de aparecer para os operadores no PDV imediatamente, sem apagar o histórico de vendas antigas que a utilizaram.

---

## 4. Configurações & Regras de Negócio

* **Múltiplos Meios de Pagamento no Caixa:** O PDV suporta divisão de pagamentos (*split payment*). O operador pode lançar parte em Dinheiro e o restante em PIX ou Cartão. Cada pagamento gera seu(s) próprio(s) lançamento(s) no financeiro.
* **Débito vs. Crédito no Financeiro:** Pagamentos em **Dinheiro**, **PIX** e **Cartão de Débito** entram no financeiro já como **Recebido**. Pagamentos em **Cartão de Crédito** (à vista ou parcelado) entram como **A Receber** na(s) data(s) prevista(s) calculada(s) pelo prazo configurado na forma de pagamento (padrão inicial de 0 dias / mesmo dia, 100% configurável pelo lojista para D+1, D+14, D+30, etc.) até serem baixados no módulo Financeiro.

---

## 5. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### Posso ter duas opções de cartão de crédito de maquininhas diferentes?
Sim. Você pode cadastrar, por exemplo, *Crédito Stone* e *Crédito PagBank* marcando a opção **Cartão de Crédito / Parcelável** e ajustando o prazo padrão de recebimento de cada uma para conciliar os extratos separadamente.

### Como lançar juros do cartão parcelado?
Ao finalizar uma venda com **Cartão de Crédito** na modalidade **Parcelado**, o campo **Valor da parcela** vem preenchido com a divisão padrão, mas é totalmente editável. Se houver juros da maquininha, basta informar o valor real de cada parcela que o financeiro registrará exatamente o valor a receber.
