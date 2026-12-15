---
id: configuracoes-equipe-e-permissoes
title: "Como Gerenciar a Equipe, Funções, Permissões e Horários de Atendimento"
slug: /configuracoes/equipe-e-permissoes
category: "Configurações"
audience: [merchant, gestor, admin]
module_key: team
summary: "Guia prático para gerenciar membros, departamentos, funções personalizadas e permissões granulares por módulo e escopo (apenas próprios registros ou toda a empresa), além de comissionamento e grade de horários."
keywords: ["equipe", "colaboradores", "membros", "permissões", "funções", "cargos", "escopo", "profissional", "horários de atendimento", "convidar colaborador", "comissões equipe"]
panel_path: "/company/{tenant}/team"
related_features: ["team", "appointments", "commissions", "sales", "contacts", "tasks", "chat", "settings"]
updated_at: "2026-12-14"
---

# Como Gerenciar a Equipe, Funções, Permissões e Horários de Atendimento

O gerenciamento de equipe permite cadastrar todos os profissionais, operadores de caixa, atendentes e gestores do seu negócio. Cada colaborador possui login individual, função atribuída com controle granular de módulos e visibilidade de dados, regras de comissionamento e grade de horários sincronizada com a agenda.

---

## 1. Pré-requisitos

* Acesso com perfil de `Proprietário (Owner)` ou função com permissão habilitada para o módulo **Time (Membros, Departamentos e Permissões)**.

---

## 2. Onde Acessar no Painel

No menu lateral do painel:
1. Acesse **Gestão > Membros da Empresa** (ou **Configurações > Equipe**).
2. Utilize as abas superiores da central de equipe para navegar entre:
   * **Membros da Empresa:** lista colaboradores ativos, função atribuída, status e ações de edição/convite.
   * **Departamentos:** organiza setores e gestores internos.
   * **Funções e Permissões:** gerencia as permissões de cada função e permite criar novas funções personalizadas.

---

## 3. Funções de Sistema e Funções Personalizadas

A plataforma traz **5 funções de sistema** pré-configuradas (que não podem ser renomeadas nem excluídas) e permite **criar novas funções personalizadas** para a realidade do seu negócio (por exemplo: *Recepcionista*, *Gerente de Loja*, *Financeiro*):

| Função | Tipo | Comportamento Padrão |
|---|---|---|
| **Proprietário (`owner`)** | Sistema (imutável) | Acesso irrestrito a toda a empresa, incluindo assinatura, faturamento e permissões. |
| **Administrador (`admin`)** | Sistema (permissões editáveis) | Acesso completo à operação, equipe, financeiro e configurações. |
| **Editor (`editor`)** | Sistema (permissões editáveis) | Gerencia operação, atendimento, catálogo, vendas e marketing. |
| **Profissional (`professional`)** | Sistema (permissões editáveis) | Acessa um resumo pessoal (**Meu Início**) e, por padrão, visualiza apenas os próprios agendamentos, comissões (somente leitura), vendas vinculadas, tarefas e conversas atribuídas. |
| **Membro (`member`)** | Sistema (permissões editáveis) | Acesso básico de leitura aos módulos liberados pela empresa. |

---

## 4. Controle de Módulos e Escopo de Dados

Na aba **Funções e Permissões**, cada função possui dois blocos de configuração:

### A. Módulos Operacionais (com controle de escopo)
Para cada módulo abaixo, você pode **habilitar/desabilitar** o acesso e escolher a **visibilidade dos dados**:
* **Apenas os seus registros (`own`):** o colaborador visualiza e opera exclusivamente os registros vinculados a ele.
* **Todos os registros da empresa (`all`):** o colaborador visualiza os registros de toda a equipe.

Módulos com controle de escopo e ações granulares:
1. **Agenda / Agendamentos:** escopo (`own` ou `all`) + ações de *criar*, *editar*, *cancelar* e *excluir*.
2. **Comissões:** escopo (`own` ou `all`) + permissão *gerenciar / marcar como paga* (quando desligada, o acesso é somente leitura).
3. **Vendas:** escopo (`own` ou `all`, filtrando vendas em que o profissional participou) + ações de *criar / lançar vendas* e *excluir*. *(A visão global de faturamento fica oculta para escopo `own`.)*
4. **Contatos / Clientes:** escopo (`own`, exibindo apenas clientes atendidos pelo profissional, ou `all`) + ações de *cadastrar*, *editar* e *excluir / exportar*.
5. **Tarefas:** escopo (`own`, exibindo apenas tarefas atribuídas ao usuário, ou `all`) + ação de *criar tarefas*.
6. **Chat / Atendimento:** escopo (`own`, exibindo apenas conversas atribuídas ao profissional, ou `all`).

### B. Módulos Administrativos e Globais
Permitem ligar ou desligar o acesso completo às áreas de gestão da empresa:
* **Dashboard Global da Empresa:** quando desligado, o colaborador vê automaticamente a tela pessoal **Meu Início**, com sua agenda do dia, comissões do mês, vendas e atalhos permitidos.
* **Financeiro Global** (Contas Bancárias, Transações, Categorias)
* **Catálogo** (Produtos, Serviços e Pacotes)
* **Marketing** (Fidelidade, Promoções e Cupons)
* **Comunicação** (Chat, Canais, Campanhas e, no submenu, Templates, Tags e Respostas Rápidas)
* **Yarm Design** (item **Design** no menu Marketing)
* **Presença Digital** (Redes Sociais, Website, Mini Site e Smart Tap no menu Marketing; o item **Biblioteca** no menu principal do painel e o ícone **Biblioteca** no app — rail do desktop ou **Apps > Biblioteca de Mídia** no celular, inclusive pastas)
* **IA & Automações** (Copilot, Agentes IA, Automações)
* **Time** (Membros, Departamentos e Permissões)
* **Configurações, Integrações, Billing e Relatórios**

### C. Copiloto e Agentes de IA
O **Zumps Copilot** segue as mesmas regras da função:
* As ferramentas de cada módulo só aparecem para quem tem o módulo liberado (ex.: sem **Financeiro Global**, o Copiloto não consulta saldo nem faz lançamentos/transferências).
* As ações granulares valem também no Copiloto (ex.: sem *cancelar* na Agenda, o Copiloto não cancela agendamentos).
* Com escopo **Apenas os seus registros**, o Copiloto só enxerga e altera os registros do próprio colaborador.
* Alterar funções pelo Copiloto exige o módulo **Time**; ninguém altera a própria função e só o proprietário concede acessos que ele mesmo não tem.
* Tarefas executadas pelo Copiloto usam as permissões de quem criou a tarefa.

---

## 5. Passo a Passo Prático

### Como Criar ou Editar uma Função e suas Permissões
1. Acesse **Membros da Empresa** e clique na aba **Funções e Permissões**.
2. Para ajustar uma função existente (como **Profissional**), clique em **Editar** na linha correspondente.
3. Para criar um novo cargo (ex.: *Recepcionista*), clique em **Nova Função**, informe nome, cor do selo e descrição.
4. Ative os módulos desejados, selecione entre **Apenas os seus registros** ou **Todos os registros da empresa** e marque as ações permitidas.
5. Clique em **Salvar**. As alterações passam a valer imediatamente tanto no menu lateral quanto nos acessos diretos por URL.

### Como Convidar um Novo Membro para a Empresa
1. Na aba **Membros da Empresa**, clique em **+ Adicionar Membro**.
2. Preencha nome, e-mail e selecione a **Função** (de sistema ou personalizada).
3. Configure as **Regras de Comissionamento** (% em serviços e % em produtos) e a **Grade de Horários** na aba correspondente.
4. Salve para enviar o acesso ao colaborador.

---

## 6. Dúvidas Frequentes & Resolução de Problemas (FAQ)

### O que acontece se um profissional tentar acessar uma URL administrativa diretamente?
O sistema bloqueia o acesso na camada de rotas e retorna erro `403` (Acesso Negado), além de ocultar os itens e grupos sem permissão no menu lateral.

### Posso excluir uma função personalizada que já tem membros vinculados?
Não. Antes de excluir uma função personalizada, reatribua os membros vinculados a outra função na aba **Membros da Empresa**. Funções de sistema nunca podem ser excluídas.

### Um colaborador sem acesso ao Financeiro consegue pedir algo financeiro ao Copiloto?
Não. As ferramentas financeiras nem são oferecidas ao Copiloto para essa função e, se chamadas, são recusadas com a orientação de pedir acesso ao administrador.

### O profissional sem vínculo de colaborador ativo consegue ver algum dado?
Não. Caso o registro de colaborador (`Employeeship`) esteja inativo ou removido, as consultas com escopo próprio falham de forma segura (*fail-closed*) e não retornam registros da empresa.
