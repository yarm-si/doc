---
id: financeiro-transacoes-e-fluxo-de-caixa
title: "Como Gerenciar Movimentações Financeiras e Fluxo de Caixa"
slug: /financeiro/movimentacoes
category: "Financeiro"
audience: [merchant, gestor, admin]
module_key: null
summary: "Guia completo sobre a gestão do fluxo de caixa: registro de entradas e saídas, despesas recorrentes e contratos, conciliação, transferências entre contas e sincronização automática com vendas do PDV."
keywords: ["financeiro", "fluxo de caixa", "movimentações", "entradas", "saídas", "receitas", "despesas", "recorrência", "despesas recorrentes", "contas bancarias", "categorias financeiras", "conciliação", "copilot financeiro"]
panel_path: "/company/{tenant}/finance/movimentacoes"
related_features: ["sales", "commissions", "bank-accounts", "financial-categories"]
updated_at: "2026-11-15"
---

# Como Gerenciar Movimentações Financeiras e Fluxo de Caixa

O módulo **Financeiro** centraliza todas as receitas e despesas da sua empresa em uma visão unificada de fluxo de caixa. Ele sincroniza automaticamente as entradas provenientes das vendas realizadas no PDV, permite configurar despesas fixas recorrentes (como aluguel, internet e contratos de fornecedores), transferir saldos entre contas e acompanhar previsões de contas a pagar e a receber.

---

## 1. Pré-requisitos

Antes de iniciar a operação do módulo financeiro:
* Certifique-se de ter cadastrado pelo menos uma conta ou caixa (ex: *Caixa Balcão*, *Conta Corrente Principal*, *Maquininha de Cartão*) em **Financeiro > Contas & Caixas**.
* Revise as categorias padrão em **Financeiro > Categorias** para garantir que as despesas e receitas reflitam a realidade do seu plano de contas.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse o menu **Financeiro**.
2. Clique em **Movimentações** (`/finance/movimentacoes`).
3. O topo da página exibe os indicadores consolidados do período:
   * **Saldo Geral:** Saldo líquido consolidado de todas as contas e caixas ativos.
   * **Receitas do Período:** Total de entradas confirmadas/pagas.
   * **Despesas do Período:** Total de saídas confirmadas/pagas.
   * **A Pagar / A Receber:** Valores com status pendente de liquidação no período.
4. No cabeçalho da página, você encontra as ações rápidas:
   * **+ Nova Entrada:** Para registrar receitas manuais avulsas ou recorrentes.
   * **- Nova Saída:** Para registrar despesas manuais avulsas ou recorrentes.
   * **Transferir:** Para realizar transferências ou sangrias entre caixas e contas com lançamento casado automático.

---

## 3. Passo a Passo Prático

### Como Lançar uma Movimentação Pontual (Entrada ou Saída)

1. Na listagem de **Movimentações**, clique em **Nova Entrada** ou **Nova Saída**.
2. Preencha os campos principais:
   * **Data / Vencimento:** Data em que a movimentação ocorreu ou está prevista para vencer.
   * **Descrição:** Nome descritivo (ex: *Compra de Produtos para Revenda*, *Manutenção de Ar-condicionado*).
   * **Valor (R$):** Valor total do lançamento.
   * **Categoria:** Classificação financeira (ex: *Fornecedores*, *Despesas Operacionais*, *Água, Luz e Internet*).
   * **Conta / Caixa:** Conta bancária ou caixa onde o valor será debitado/creditado.
   * **Forma de Pagamento:** Forma utilizada (PIX, Dinheiro, Boleto, Cartão).
   * **Cliente / Contato:** Pessoa ou fornecedor vinculado (opcional).
   * **Situação:** Selecione se o valor já foi **Pago / Recebido** ou se ficará como **Pendente (A Pagar / A Receber)**.
   * **Observações:** Detalhes adicionais, notas ou número de documento.
3. Clique em **Criar**. O lançamento refletirá imediatamente nos totais e no extrato.

---

### Como Configurar Despesas e Contas Recorrentes

Para despesas fixas ou contratos contínuos, você não precisa lançar manualmente mês a mês. O sistema automatiza a projeção de contas a pagar através do switch **Repetir este lançamento (Recorrente)**:

1. No modal de **Nova Saída** (ou Nova Entrada), ative o switch **Repetir este lançamento (Recorrente)** (localizado logo acima do campo de Observações).
2. Configure a frequência e o tipo de duração:
   * **Frequência:** Escolha entre **Mensal** (padrão), **Semanal**, **Quinzenal** ou **Anual**.
   * **Tipo de Duração:**
     * **Número fixo de parcelas (ex: 12 meses):** Ideal para contratos com fornecedores, assessoria ou compras com prazo fechado (ex: *contrato de 1 ano pagando R$ 200/mês*).
       * Informe a **Quantidade de Parcelas / Meses** (ex: `12`).
       * O sistema gera antecipadamente todos os lançamentos futuros com vencimentos mês a mês e numeração de parcela automática: `(1/12)` a `(12/12)`.
       * A primeira parcela respeita a situação definida no formulário; as parcelas futuras são criadas como **Pendente (A Pagar)** para projeção no fluxo de caixa.
     * **Tempo indeterminado (sem data de término):** Ideal para contas contínuas de consumo e serviços (ex: *Conta de Internet de R$ 200/mês*, *Aluguel*, *Software*, *Contabilidade*).
       * O sistema adota o padrão de mercado de **Janela Móvel (Rolling Window)**: gera imediatamente o mês atual + os 2 meses subsequentes (3 ocorrências).
       * O agendador diário do sistema (`finance:process-recurring`) repõe continuamente a projeção dos próximos 60 a 90 dias, mantendo seu fluxo de caixa sempre abastecido sem poluir o banco com anos infinitos ou desnecessários.
3. Clique em **Criar**.
4. **Identificação na Tabela:** Movimentações recorrentes são identificadas pelo ícone 🔁 e trazem na descrição o selo `Recorrência (X/Total)` ou `Recorrente`.

---

### Gestão e Cancelamento de Recorrências

* **Excluir uma única parcela/mês:** Clique no botão de excluir (lixeira) na linha desejada. O sistema apagará **apenas aquela movimentação pontual**, mantendo intactas as parcelas dos outros meses e a regra de recorrência.
* **Cancelar o contrato / Encerrar a assinatura:** Clique na ação **Cancelar Recorrência** na linha da movimentação. O sistema cancela a regra e remove em lote todas as movimentações futuras pendentes daquela despesa.

---

### Filtros Rápidos, Abas e Busca por Mês

A listagem de movimentações conta com filtros rápidos no topo para agilizar a rotina:
* **Filtro por Mês (Select):** Selecione rapidamente qualquer mês do ano (ex: *Novembro / 2026*, *Dezembro / 2026*, *Janeiro / 2027*) para ver as contas daquele mês sem precisar digitar datas iniciais e finais.
* **Período (DateRange):** Permite selecionar um intervalo customizado de datas (ex: de 05/11 a 20/11).
* **Filtros por Conta, Categoria e Forma de Pagamento:** Isole os lançamentos de uma conta bancária específica ou de um grupo de despesas.
* **Abas de Navegação:**
  * **Todas:** Visão completa do extrato.
  * **Entradas:** Apenas receitas e vendas.
  * **Saídas:** Apenas despesas, compras e pagamentos.
  * **Pendentes:** Exibe apenas as contas pendentes (com badge numérico indicando a quantidade de pendências a vencer/a pagar).

---

### Transferência entre Contas e Sangria de Caixa

Para transferir valores entre contas (ex: retirar dinheiro da gaveta do caixa balcão e depositar no banco):
1. Clique no botão **Transferir** no cabeçalho de Movimentações.
2. Selecione a **Conta de Origem** (de onde sai o dinheiro) e a **Conta de Destino** (onde entra o dinheiro).
3. Informe o **Valor**, a **Data da Transferência** e uma observação (ex: *Sangria do caixa balcão para depósito no Bradesco*).
4. Clique em **Confirmar**. O sistema realiza a operação atômica criando automaticamente uma saída na conta de origem e uma entrada na conta de destino vinculadas entre si.

---

### Sincronização Automática com Vendas do PDV

Você não precisa lançar as vendas manualmente no financeiro. Toda vez que uma venda é concluída no **PDV** ou recebe um pagamento em **Vendas**:
1. **Dinheiro, PIX e Cartão de Débito:** criam automaticamente uma movimentação de **Entrada** com status **Recebido** na data da venda (Dinheiro no *Caixa Balcão*; PIX e Débito na *Conta Principal*), atualizando o saldo imediatamente.
2. **Cartão de Crédito (À vista ou Parcelado):** criam movimentações de **Entrada** com status **A Receber** (`Pendente`):
   * **À vista (1x):** 1 lançamento com vencimento no prazo padrão da forma (padrão `0 dias` / mesmo dia, ou nos dias configurados na forma de pagamento) ou na data editada na venda.
   * **Parcelado (Nx):** 1 lançamento por parcela (ex: `Venda #00123 - Cartão de Crédito (1/3)`, `(2/3)`, `(3/3)`), espaçadas a cada 30 dias a partir do **1º vencimento** informado, usando o valor da parcela lançado na venda (inclusive quando editado para incluir juros).
3. **Pagamentos Mistos:** se o cliente pagar parte em Dinheiro e parte no Cartão, cada meio de pagamento gera seus respectivos lançamentos na conta correta.
4. **Cancelamento / Estorno:** se a venda for cancelada ou estornada, os lançamentos vinculados são removidos automaticamente para não distorcer o fluxo de caixa.

---

### Conciliação e Baixa de Lançamentos Pendentes

Para liquidar uma conta a pagar ou a receber que havia sido lançada como pendente:
1. Localize a movimentação na tabela (utilize a aba ou filtro **Pendente**).
2. Na coluna de ações, clique no botão **Dar Baixa (Pago)** ou **Dar Baixa (Recebido)**.
3. O status mudará imediatamente para **Pago / Recebido**, atualizando o saldo bancário correspondente.

---

## 4. Operação com o Copilot AI (Assistente Financeiro)

O **Copilot AI** da empresa possui habilidades financeiras nativas (`copilot-financeiro`) e pode registrar suas movimentações via chat em linguagem natural:

* **Despesa Recorrente / Contrato:**
  * *"Lança para mim um contrato de fornecedor de R$ 200 por mês durante 1 ano"*
  * *"Cadastra a conta de internet de R$ 200 todo mês como despesa"*
  * O Copilot identifica se é contínua ou parcelada, define a categoria adequada e gera os lançamentos automaticamente.
* **Despesa ou Receita Avulsa:**
  * *"Paguei R$ 50 de motoboy hoje no dinheiro"*
  * *"Recebi R$ 350 via PIX de um serviço prestado"*
* **Consultas de Saldo e Extrato:**
  * *"Qual o saldo do meu caixa balcão e das contas bancárias?"*
  * *"O que tenho a pagar pendente este mês?"*
* **Dar Baixa em Contas:**
  * *"Acabei de pagar o boleto da conta de energia de R$ 280"*
  * O Copilot localiza o lançamento pendente e dá a baixa instantaneamente.

---

## 5. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### Qual a diferença entre "Número fixo de parcelas" e "Tempo indeterminado" nas despesas recorrentes?
* **Número fixo:** Tem quantidade de parcelas definida (ex: 12 meses). O sistema gera todas as 12 ocorrências no contas a pagar de uma só vez, cada uma com o sufixo da parcela `(1/12)` até `(12/12)`.
* **Tempo indeterminado:** Não tem prazo final (ex: internet, água, aluguel). O sistema mantém uma janela contínua dos próximos 60 a 90 dias atualizada diariamente, permitindo que você reajuste o valor quando necessário sem precisar editar dezenas de parcelas futuras.

### Se o valor da minha conta de internet subir daqui a alguns meses, como faço?
Para contas por tempo indeterminado, basta editar o valor na movimentação do mês vigente ou na regra. Como o sistema não cria anos infinitos com antecedência desnecessária, seus lançamentos futuros distantes não ficam desatualizados.

### Se eu excluir uma parcela de um contrato recorrente, o contrato todo é cancelado?
Não. Ao clicar em **Excluir** na linha da tabela, você apaga apenas aquela ocorrência específica (por exemplo, se você teve uma isenção pontual naquele mês). Para cancelar o contrato e todas as parcelas futuras restantes, utilize a ação **Cancelar Recorrência**.

### O valor de uma venda no PDV não apareceu nas movimentações financeiras. O que houve?
Verifique se a venda foi concluída com status **Paga** (`Paid`). Vendas com pagamento pendente, canceladas ou orçamentos em aberto não geram movimentação de entrada até que o pagamento seja confirmado.

### Como funciona o pagamento de comissões para a equipe?
Ao fechar e pagar comissões na tela de **Comissões**, o sistema cria automaticamente uma movimentação de saída (`Despesa`) na categoria **Equipe e Comissões**, evitando lançamentos duplicados ou cálculos manuais.
