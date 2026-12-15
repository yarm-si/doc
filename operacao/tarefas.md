---
id: operacao-tarefas-quadros-subtarefas
title: "Como Gerenciar Tarefas, Quadros e Subtarefas da Equipe e Agentes de IA"
slug: /operacao/tarefas
category: "Operação"
audience: [merchant, admin, gestor, operador]
module_key: tasks
summary: "Organize as demandas da empresa em múltiplos quadros (Kanban e Lista), delegue tarefas e subtarefas para pessoas da equipe ou agentes de IA, e acompanhe prazos, comentários e filtros em tempo real."
keywords: ["tarefas", "quadros", "boards", "kanban", "lista", "subtarefas", "delegar", "agente de ia", "filtros", "busca de tarefas", "arquivar quadro"]
panel_path: "/company/{tenant}/tasks/board"
related_features: ["tasks", "ai_agent", "calendar", "copilot"]
updated_at: "2026-12-14"
---

# Como Gerenciar Tarefas, Quadros e Subtarefas da Equipe e Agentes de IA

O módulo de **Tarefas** centraliza o trabalho operacional da equipe e das rotinas executadas por **Agentes de IA** em um único espaço, com organização em **múltiplos quadros**, visualização em **Kanban** ou **Lista expansível**, **subtarefas** completas e **busca com filtros avançados**.

---

## 1. Pré-requisitos

* O módulo **Tarefas** (`tasks`) deve estar habilitado para a empresa.
* O usuário deve possuir permissão de acesso ao módulo **Tarefas** configurada em **Configurações > Equipe e Permissões**.
* Para atribuir tarefas ou subtarefas a **Agentes de IA**, o módulo de **Agentes de IA** (`ai_agent`) também deve estar ativo. Sem ele, o uso para tarefas de pessoas funciona normalmente.

---

## 2. Onde Acessar no Painel

* No menu lateral, acesse **Operação > Tarefas**.
* Tarefas com data de vencimento definida também aparecem no **Calendário** da empresa (quando o filtro **Tarefas** estiver marcado), com atalho direto para abrir os detalhes da tarefa.

---

## 3. Passo a Passo Prático

### 3.1. Criar e Alternar entre Quadros (Boards)

Toda empresa possui o quadro padrão **Geral**, mas você pode criar quadros dedicados por área ou projeto (por exemplo: *Marketing*, *Financeiro*, *Loja Centro*, *Lançamento*).

1. No topo da tela de **Tarefas**, à direita do título, clique em **Novo quadro**.
2. Preencha o **Nome do quadro**, uma **Descrição** opcional e escolha uma **Cor**.
3. Clique em **Salvar**. O painel alterna automaticamente para o novo quadro.
4. Para trocar de quadro a qualquer momento, use o **seletor de quadro** ao lado direito do título (a URL é atualizada com `?board=`, facilitando compartilhar links diretos).
5. Para **editar**, **arquivar**, **restaurar** ou **excluir** um quadro (exceto o padrão **Geral**), clique no menu **⋮** ao lado do seletor de quadro:
   * **Arquivar quadro:** oculta o quadro dos quadros ativos preservando o histórico; ele continua acessível no grupo *Quadros arquivados* do seletor para consulta ou restauração.
   * **Excluir quadro:** se o quadro estiver vazio, é excluído imediatamente. Se ainda tiver tarefas, o sistema pede confirmação e move automaticamente todas as tarefas (e suas subtarefas) para o quadro **Geral**.

### 3.2. Criar uma Tarefa (para Pessoa ou Agente de IA)

1. No topo da página, clique em **Nova tarefa**.
2. Escolha o **Quadro** (já vem pré-selecionado com o quadro atual).
3. Informe o **Título** e a **Instrução** (suporta formatação Markdown com pré-visualização).
4. Em **Responsável**, selecione uma **pessoa da equipe** (com foto/avatar) ou um **Agente de IA** disponível na busca do seletor.
5. Opcionalmente, defina **Prazo**, **Repetir tarefa** (*Não repetir*, *Todo dia*, *Toda semana*, *Todo mês*, *Todo ano*), **Termina em** e vincule arquivos da **Biblioteca de Mídia** (no app, o seletor navega por pastas e subpastas; veja [Biblioteca de Mídia](../marketing/biblioteca-de-midia.md)).
6. Para tarefas atribuídas a **Agentes de IA**, a opção **Permitir ações na loja** vem desmarcada por padrão — marque-a apenas se desejar que o agente execute ações de escrita no painel.
7. Clique em **Salvar**.

> **Importante para tarefas de Agente:** novas tarefas criadas manualmente nascem na coluna **Aberta**. Mova a tarefa para **Pronto para início** para liberar a execução automática pelo agente. Enquanto o agente estiver trabalhando em **Em andamento**, o card exibe uma borda animada de destaque.

### 3.3. Criar e Acompanhar Subtarefas

Qualquer tarefa principal pode ser dividida em **subtarefas** (1 nível de profundidade). Cada subtarefa funciona como uma tarefa completa: tem status próprio, comentários, anexos, prazo e pode ser atribuída tanto a pessoas quanto a Agentes de IA.

1. Clique sobre uma tarefa principal para abrir o painel lateral de detalhes.
2. Na seção **Subtarefas**, clique em **+ Nova subtarefa**.
3. Preencha título, instrução, responsável (pessoa ou agente) e prazo opcional, e clique em **Salvar**.
4. Na lista de subtarefas dentro do pai, você pode:
   * Marcar/desmarcar o botão **✓** para concluir ou reabrir rapidamente a subtarefa.
   * Clicar no nome da subtarefa para abri-la no painel lateral e usar o link **← Voltar para: [Tarefa pai]** no topo para retornar ao pai.
5. No **Kanban**, a tarefa pai exibe o badge de progresso **✓ concluídas/total** (ex.: `✓ 1/2`), e cada subtarefa também aparece na coluna do seu próprio status com o selo `↳ [Título da tarefa pai]`.
6. Na **Lista**, as subtarefas ficam agrupadas sob a tarefa pai — clique na seta **▸ / ▾** ou no badge **✓ X/Y** para expandir ou recolher os subitens.

### 3.4. Usar Busca e Filtros

Na mesma linha do alternador **Kanban | Lista**, utilize os filtros combinados (sincronizados na URL):

* **Buscar tarefas...:** pesquisa por texto no título e na instrução. Na visão **Lista**, se uma subtarefa corresponder à busca, a tarefa pai é expandida automaticamente para exibir o resultado.
* **Responsável (com avatar):** filtre por *Todos os responsáveis*, *Minhas tarefas*, *Somente pessoas*, *Somente agentes de IA*, ou selecione uma pessoa/agente específico.
* **Prazo:** *Qualquer prazo*, *Atrasadas*, *Vence hoje*, *Próximos 7 dias* ou *Sem prazo*.
* **Tipo:** *Todos os tipos*, *Somente principais* ou *Somente subtarefas*.
* **Ocultar concluídas:** esconde rapidamente tarefas já finalizadas.
* **Limpar filtros:** aparece quando algum filtro está ativo para restaurar a visualização padrão.
* **No celular (mobile):** os filtros ficam recolhidos para economizar espaço — toque no **ícone de busca (lupa)** ao lado do switch **Kanban | Lista** para abrir ou fechar os filtros.

### 3.5. Criar e Gerenciar pelo Copiloto de IA

Você também pode pedir em linguagem natural ao **Copiloto** (ou aos agentes especialistas da equipe):
* *"Liste meus quadros de tarefas"* ou *"Crie um quadro chamado Lançamento de Inverno"*.
* *"Crie uma tarefa no quadro Lançamento de Inverno para preparar a campanha e adicione duas subtarefas: aprovar orçamento comigo e criar ideias de posts com o agente de marketing"*.
* *"Quais tarefas estão pendentes no quadro Financeiro?"*

---

## 4. Configurações & Regras

* **Colunas padrão compartilhadas:** todos os quadros utilizam as 6 colunas padrão (**Aberta**, **Pronto para início**, **Em andamento**, **Aguardando aprovação**, **Concluída** e **Parada**), garantindo que o fluxo de execução dos Agentes de IA funcione de forma idêntica em qualquer quadro.
* **Regras de Subtarefas:**
  * Profundidade máxima de **1 nível** (uma subtarefa não pode ter sub-subtarefas).
  * Subtarefas **não possuem recorrência própria** e sempre acompanham o quadro da tarefa pai (mover a tarefa pai de quadro move todas as subtarefas juntas).
  * Concluir todas as subtarefas **não** conclui a tarefa pai automaticamente — a conclusão do pai permanece manual.
  * Excluir uma tarefa pai exclui suas subtarefas em cascata (o sistema exibe um aviso com a quantidade antes de confirmar).
* **Recorrência em tarefas de pessoas:** ao mover uma tarefa recorrente de pessoa para **Concluída**, o sistema avança automaticamente o prazo para a próxima ocorrência e reabre a tarefa em **Aberta** até a data de término configurada.
* **Tarefas paradas:** mover uma tarefa para **Parada** impede novas execuções automáticas de agentes. Para retomar, mova-a primeiro para **Aberta**.
* **Escopo "Apenas os seus registros":** colaboradores com escopo restrito visualizam tarefas atribuídas a eles e também tarefas principais que possuam ao menos uma subtarefa atribuída a eles.
* **Webhooks de saída (Integrações):** em **Integrações > Webhooks**, você pode assinar os eventos da categoria **Tarefas** (`task.created`, `task.status_changed`, `task.run_queued`, `task.run_started`, `task.run_succeeded` e `task.run_failed`) para integrar criações, mudanças de coluna e execuções de agentes com sistemas externos (como n8n, Make ou Zapier). O payload inclui dados do quadro (`board_id`, `board_name`) e de subtarefa (`parent_id`, `is_subtask`).

---

## 5. Dúvidas Frequentes & Resolução de Problemas (FAQ)

**Por que não consigo arquivar ou excluir o quadro "Geral"?**
O quadro **Geral** é o quadro padrão da empresa e serve como destino seguro para tarefas quando outros quadros são excluídos. Por isso ele não pode ser arquivado nem excluído.

**O que acontece com as tarefas quando eu excluo um quadro?**
Nenhuma tarefa é perdida. Antes de excluir um quadro que ainda tenha tarefas, o sistema pede confirmação e transfere automaticamente todas as tarefas (e suas subtarefas) para o quadro **Geral**.

**Minha tarefa atribuída a um Agente de IA não iniciou sozinha. O que verificar?**
Confira três pontos: (1) a tarefa precisa estar na coluna **Pronto para início** (tarefas em **Aberta** ou **Parada** não executam automaticamente); (2) deve haver um **Prazo** definido e já atingido no fuso horário da loja; e (3) o módulo de **Agentes de IA** precisa estar habilitado.

**Posso arrastar cards entre colunas no celular?**
No celular, o Kanban usa rolagem horizontal entre colunas sem arraste (para evitar toques acidentais). Para mudar o status de uma tarefa no mobile, toque no card para abrir os detalhes e altere o campo **Status**.
