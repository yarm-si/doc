---
id: financeiro-comissoes-e-equipe
title: "Como Configurar e Operar o Comissionamento de Vendas e Atendimentos"
slug: /financeiro/comissoes
category: "Financeiro"
audience: [merchant, gestor, admin]
module_key: null
summary: "Guia completo sobre o sistema de comissões da plataforma: configuração por colaborador e por serviço, cálculo sobre valor líquido, deduplicação com agendamentos, emissão de extratos e fechamento financeiro em lote."
keywords: ["comissões", "comissionamento", "equipe", "fechamento de comissões", "atendimento", "porcentagem", "pagar comissão", "extrato de comissões"]
panel_path: "/company/{tenant}/finance/comissoes"
related_features: ["team", "services", "sales", "appointments", "finance"]
updated_at: "2026-10-30"
---

# Como Configurar e Operar o Comissionamento de Vendas e Atendimentos

O sistema de comissões da plataforma foi projetado para oferecer **simplicidade operacional e precisão financeira**. Ele calcula automaticamente as comissões devidas a cada membro do time por vendas de produtos ou atendimentos de serviços, assegura o cálculo sobre o valor líquido real (já deduzidos descontos e cupons) e gera automaticamente o registro de despesa no fluxo de caixa no momento do pagamento.

---

## 1. Pré-requisitos

1. Membros da equipe cadastrados em **Configurações > Equipe**.
2. Serviços cadastrados em **Catálogo > Serviços** e/ou produtos em **Catálogo > Produtos**.
3. Pelo menos uma conta bancária ou caixa configurado em **Financeiro > Contas & Caixas** para registrar a saída no momento do acerto.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse o menu **Financeiro**.
2. Clique em **Comissões** (`/finance/comissoes`).
3. O topo da página exibirá quatro cards informativos em tempo real:
   * **Total a Pagar:** Montante pendente de comissões a serem pagas à equipe.
   * **Total Já Pago:** Comissões já liquidadas no período selecionado.
   * **Saldo Geral:** Total acumulado no período (pendentes + pagas).
   * **Volume Base:** Valor total faturado em vendas e serviços que serviu de base para as comissões.

---

## 3. Como Configurar as Regras de Comissionamento

### Regra Padrão no Perfil do Colaborador

1. No menu lateral, acesse **Configurações > Equipe**.
2. Clique em **Editar** no membro do time desejado.
3. Na seção **Regras de Comissionamento**, configure os percentuais padrão:
   * **% Comissão em Serviços:** Percentual que o colaborador recebe sobre qualquer serviço atendido (ex: `40%`).
   * **% Comissão em Vendas de Produtos:** Percentual que o colaborador recebe quando realiza a venda de produtos da loja no balcão (ex: `10%`).
4. Clique em **Salvar alterações**.

---

### Sobrescrita Opcional por Serviço Específico

Caso algum serviço da sua loja tenha uma margem diferente (por exemplo, procedimentos que usam insumos caros ou serviços promocionais):
1. Acesse **Catálogo > Serviços**.
2. Clique em **Editar** no serviço desejado.
3. Na aba **Configurações**, localize o campo **% de Comissão Específica**.
4. Defina o percentual que será aplicado a esse serviço, independentemente do percentual geral do colaborador (ex: `25%`).
5. Se deixar o campo em branco, o sistema utilizará automaticamente a taxa padrão cadastrada no perfil do profissional.

---

## 4. Como as Comissões são Geradas Automaticamente

O sistema gera os lançamentos de comissão através de dois gatilhos:

```
                      [ GATILHOS ]
               ┌───────────────────────┐
               │  Venda Paga no PDV    │──────┐
               └───────────────────────┘      │
                                              ▼
                                   ┌──────────────────────┐
                                   │  Cálculo Automático  │
                                   │ (Líquido Proporcional│
                                   │  + Anti-Duplicidade) │
                                   └──────────────────────┘
               ┌───────────────────────┐      │
               │ Agendamento Concluído │──────┘
               └───────────────────────┘
                                              │
                                              ▼
                                   ┌──────────────────────┐
                                   │ Comissões Pendentes  │
                                   │ (Financeiro >        │
                                   │  Comissões)          │
                                   └──────────────────────┘
```

1. **Vendas Concluídas no PDV:** Ao finalizar uma venda com pagamento confirmado no PDV, o sistema identifica os itens que possuem colaborador atribuído e cria as respectivas comissões com status `A Pagar` (`Pending`).
2. **Conclusão de Agendamentos na Agenda:** Ao alterar o status de um agendamento para **Concluído** (`Finished`) no calendário ou na listagem de agendamentos, a comissão correspondente ao serviço do profissional é gerada imediatamente.
3. **Proteção Anti-Duplicidade (Agenda + PDV):** Se um cliente realizou um serviço agendado e o pagamento for registrado posteriormente na Frente de Caixa (PDV), o sistema vincula o agendamento à venda e atualiza a comissão existente sem gerar duplicidade.
4. **Cálculo sobre Valor Líquido:** Se a venda teve cupom de desconto ou abatimento proporcional, a comissão incide apenas sobre o valor líquido efetivamente recebido pelo caixa.

---

## 5. Fechamento, Extratos e Pagamento

### Como Visualizar e Emitir o Extrato do Profissional

1. Na tela **Financeiro > Comissões**, você pode utilizar os filtros no topo:
   * **Profissional:** Filtre por um membro específico da equipe.
   * **Período:** Selecione a semana, quinzena ou mês desejado.
   * **Status:** Visualize apenas comissões *A Pagar* ou *Pagas*.
2. Clique no botão de cabeçalho **Extrato / Relatório**.
3. O sistema abrirá um relatório formatado agrupado por profissional, detalhando cada atendimento/venda, data, base de cálculo e valor devido.
4. Clique em **Imprimir Extrato** para gerar um comprovante em PDF ou imprimir diretamente para assinar com o profissional.

---

### Como Realizar a Baixa (Individual ou em Lote)

Quando chegar o dia do fechamento (semanal, quinzenal ou mensal):
1. Acesse **Financeiro > Comissões** e selecione a aba **A Pagar**.
2. **Baixa Individual:** Na linha da comissão correspondente, clique na ação **Pagar Comissão**. Selecione a conta de onde sairá o valor e a data do pagamento.
3. **Baixa em Lote (Fechamento do Período):**
   * Selecione múltiplos itens marcando a caixa de seleção ao lado de cada linha (ou clique na caixa do cabeçalho para marcar todos os pendentes).
   * No menu de ações em lote no rodapé da tabela, clique em **Pagar Comissões Selecionadas**.
   * Informe a data de pagamento e a conta de saída bancária/caixa.
   * Confirme a operação.
4. O sistema marca as comissões como **Pagas** (`Paid`) e cria **automaticamente uma saída financeira** na categoria **Equipe e Comissões**, mantendo seu fluxo de caixa perfeitamente conciliado.

---

## 6. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### O que acontece se uma venda for cancelada no PDV?
Se a comissão gerada ainda estiver com status `A Pagar` (`Pending`), o cancelamento ou estorno da venda removerá automaticamente a comissão pendente. Se a comissão já tiver sido paga ao profissional, ela será mantida para auditoria histórica e exibirá o alerta de cancelamento da origem.

### Posso lançar uma comissão avulsa que não veio do PDV ou da Agenda?
Sim. Na tela **Financeiro > Comissões**, clique em **+ Nova Comissão**. Você poderá selecionar o profissional, preencher o tipo (serviço ou produto), valor base, percentual ou valor final, data e observações.

### É possível reabrir uma comissão marcada como paga por engano?
Sim. Localize a comissão na aba **Pagas**, clique no menu de opções da linha e selecione **Reabrir Comissão**. O sistema reverte o status para `A Pagar` e remove a movimentação financeira de saída gerada no fechamento.
