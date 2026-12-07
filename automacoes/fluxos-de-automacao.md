---
id: automacoes-fluxos-em-canvas
title: "Automações e Fluxos em Canvas (WhatsApp, Agendamentos, Instagram e Slack)"
slug: /automacoes/fluxos-em-canvas
category: "Automações & Fluxos"
audience: [merchant, admin, gestor, operador]
module_key: null
summary: "Crie e gerencie fluxos visuais de automação por eventos do sistema, agenda periódica ou disparo manual com filtros, condições de diferença de datas, esperas, envio de WhatsApp, tags, tarefas, respostas no Instagram e mensagens no Slack."
keywords: ["automacoes", "fluxos", "canvas", "reguas", "whatsapp automatico", "lembrete de agendamento", "diferenca de datas", "buscar contatos", "buscar agendamentos", "instagram comentario direct", "dm automatica", "slack", "mensagem slack"]
panel_path: "/app/{tenant}/automations/flows"
related_features: ["whatsapp", "appointments", "crm", "instagram", "slack", "tasks", "copilot"]
updated_at: "2026-03-12"
---

# Automações e Fluxos em Canvas

O módulo de **Automações e Fluxos** permite desenhar jornadas visuais completas (no formato de blocos conectados da esquerda para a direita) para enviar notificações no WhatsApp, lembrar horários de agenda, reengajar clientes inativos, segmentar contatos, criar tarefas para a equipe, responder comentários no Instagram e reagir a mensagens do Slack com transição para a Inteligência Artificial.

---

## 1. Pré-requisitos

* **WhatsApp (envios ativos):** para fluxos que disparam mensagens proativas, é necessário ter pelo menos um canal de WhatsApp conectado e ativo na plataforma e modelos de mensagem (templates) aprovados pela Meta.
* **Instagram (comentários → Direct):** para responder comentários e enviar Private Reply automaticamente, a conta do Instagram comercial precisa estar conectada ao painel.
* **Slack (DM / menção → resposta):** para o gatilho *Mensagem Slack recebida* e o bloco *Enviar mensagem Slack*, o workspace precisa estar conectado em **Comunicação > Canais**. Veja [Como Conectar o Slack](../comunicacao/como-conectar-slack.md).
* **Fuso horário da empresa:** configurado corretamente nos dados da empresa para que horários de agenda, esperas e comparações de datas funcionem no horário local da loja.

---

## 2. Onde Acessar no Painel

1. No menu lateral do painel, acesse **Automações > Fluxos** (`/app/{tenant}/automations/flows`).
2. Toda conta nova já recebe **9 fluxos padrão pausados** (carimbo recebido e o ciclo completo de agendamentos). Ative só o que fizer sentido para a loja.
3. **Boas-vindas** e **Prêmio de carimbos** ficam disponíveis na galeria (**Usar modelo pronto**), sem nascerem automaticamente.
4. Na listagem você também pode:
   * Visualizar fluxos ativos, pausados e rascunhos, versão publicada e contagem de execuções.
   * Abrir a galeria (confirmação, lembrete, pós-atendimento, boas-vindas, fidelidade, comentário no Instagram → DM, etc.).
   * Criar um fluxo em branco ou editar um existente no **Editor Visual em Tela Cheia**.
5. O histórico detalhado de disparos fica em **Automações > Execuções de Fluxos**.

---

## 3. Passo a Passo Prático

### 3.1. Escolher o Gatilho (Início do Fluxo)

Ao abrir o editor visual e clicar no bloco **Gatilho**, selecione uma das três formas de iniciar o fluxo:

1. **Evento do sistema:** dispara instantaneamente quando algo acontece na plataforma (ex.: *Contato criado*, *Agendamento criado*, *Lembrete de agendamento*, *Carimbo recebido*, *Comentário social recebido*, *Mensagem Slack recebida*). Use o campo **Buscar evento...** para filtrar por palavra-chave ou navegar pelas categorias (*Contatos*, *Agendamentos*, *Fidelidade*, *Cupons*, *Redes Sociais*, *Mensagens*, *Tarefas*).
2. **Agenda:** dispara automaticamente em intervalos recorrentes (**A cada N minutos ou horas**, **Diário**, **Semanal**, **Mensal**) ou em uma **Data única**. É possível visualizar uma prévia dos próximos horários de disparo no próprio painel lateral.
3. **Manual:** dispara sob demanda pelo botão **Executar** no topo do editor.

---

### 3.2. Adicionar Blocos, Conectar Saídas e Publicar

1. Na barra lateral esquerda (**Blocos disponíveis**), clique ou arraste os blocos desejados para o canvas:
   * **Lógica e Tempo:** `Condição (If / Else)` (saídas *Verdadeiro* e *Falso*) e `Aguardar (Delay)` (por minutos/horas/dias ou até um horário específico do dia).
   * **Dados e Segmentação:** `Buscar contatos` e `Buscar agendamentos` (saídas *Para cada* e *Vazio*). Na **conta ZERO**, também: `Buscar empresas`, `Buscar assinaturas`, `Buscar onboarding` e `Buscar usuários` (consultas cross-tenant para rotinas da plataforma).
   * **WhatsApp:** `Enviar WhatsApp (Template)`.
   * **Mensagens (Slack):** `Enviar mensagem Slack` (texto; opção de responder no mesmo fio da DM/menção).
   * **Instagram:** `Responder comentário (Instagram)` e `Enviar DM (Instagram Private Reply)` (saídas *Enviada* e *Não permitida*).
   * **CRM & Operação:** `Aplicar tag` (na conversa, no contato ou em ambos), `Criar tarefa` e `Contexto para IA (Handoff)`.
   * **Gatilhos exclusivos da conta ZERO:** eventos `platform.*` (usuário registrado, empresa criada, assinatura criada/expirada, onboarding criado/claimado/concluído/etapa alterada).
2. Conecte a bolinha de saída de um bloco à entrada do bloco seguinte (fluxo da esquerda para a direita).
3. Use os botões da barra superior:
   * **Organizar:** alinha automaticamente todos os blocos no canvas.
   * **Validar:** verifica se há blocos desconectados, configurações obrigatórias ausentes ou ciclos inválidos.
   * **Salvar rascunho:** salva o rascunho sem alterar a versão que está em execução no momento.
   * **Publicar:** gera uma nova versão publicada e ativa o fluxo.

---

### 3.3. Exemplos Práticos Comuns

#### Exemplo A — Verificar contatos periodicamente com diferença em dias
> Cenário: *"A cada 5 horas, buscar contatos cujo cadastro tenha diferença de 5 dias em relação a hoje."*

1. No **Gatilho**, selecione **Agenda → A cada N min/horas** e defina **5 Horas**.
2. Conecte o bloco **Buscar contatos** (ajuste filtros opcionais como *Com telefone*, *Tags*, *Saúde do cliente* ou *Nível de fidelidade*).
3. Conecte a saída **Para cada** do bloco `Buscar contatos` a um bloco **Condição (If / Else)**.
4. Na condição, escolha o campo **Data de cadastro do contato (`contact.created_at`)**, selecione o operador **Diferença de data/tempo (hoje/agora)** e configure:
   * Comparador: **Igual a (=)** (ou **Diferente de (!=)** conforme a regra desejada)
   * Quantidade: **5** · Unidade: **Dias** · Direção: **Atrás (passado)**
5. Conecte a saída **Verdadeiro** ao bloco **Enviar WhatsApp (Template)**.

#### Exemplo B — Lembrete próximo ao horário do agendamento (diferença em minutos)
> Cenário: *"A cada 5 minutos, verificar agendamentos reservados que acontecerão em até 30 minutos."*

1. No **Gatilho**, selecione **Agenda → A cada N min/horas** e defina **5 Minutos**.
2. Conecte o bloco **Buscar agendamentos** (janela *Hoje e futuros*, status *Reservado*, *Contato com telefone*).
3. Conecte a saída **Para cada** a um bloco **Condição (If / Else)** com **Todas (E)**:
   * Regra 1: **Data e hora agendada (`appointment.scheduled_at`)** → *Diferença de data/tempo* → **Menor ou igual (<=)** **30 Minutos** **À frente (futuro)**.
   * Regra 2: **Data e hora agendada (`appointment.scheduled_at`)** → *Diferença de data/tempo* → **Maior ou igual (>=)** **0 Minutos** **À frente (futuro)**.
4. Conecte **Verdadeiro** ao bloco **Enviar WhatsApp (Template)**.

#### Exemplo C — Comentário no Instagram → Direct + Handoff para IA
1. No **Gatilho**, escolha **Evento do sistema → Comentário social recebido**, selecione a conta (ou todas), o escopo de posts e as palavras-chave.
2. Conecte **Responder comentário (Instagram)** com variações de resposta pública (alternadas automaticamente).
3. Conecte **Enviar DM (Instagram Private Reply)** com o texto e até 3 botões de link.
4. Conecte a saída **Enviada** ao bloco **Contexto para IA (Handoff)** para instruir o agente de atendimento sobre como continuar a conversa caso o cliente responda.

#### Exemplo D — Mensagem no Slack com palavra-chave → resposta no fio
1. Conecte o Slack em **Comunicação > Canais** ([guia](../comunicacao/como-conectar-slack.md)).
2. No **Gatilho**, escolha **Evento do sistema → Mensagem Slack recebida**.
3. Defina superfície (**DM ou menção**), palavras-chave (ex.: `ajuda`, `suporte`) e um cooldown (ex.: 60 minutos).
4. Conecte **Enviar mensagem Slack** com o texto (variáveis como `{{contact.name}}` e `{{trigger.matched_keyword}}`) e marque **Responder no mesmo fio Slack**.
5. Opcional: conecte **Contexto para IA (Handoff)** ou **Aplicar tag**.
6. **Publicar**. Quando o fluxo casar, a IA do canal não responde em duplicidade naquela mensagem.

---

## 4. Configurações & Regras

* **Canal WhatsApp padrão automático:** no bloco `Enviar WhatsApp (Template)`, você não precisa escolher manualmente um canal em cada fluxo caso sua empresa possua um canal padrão ativo — basta manter a opção **Padrão da empresa (automático)**. Fluxos criados a partir de modelos de sistema também resolvem o template padrão automaticamente até que você escolha um personalizado.
* **Versionamento seguro:** quando um fluxo é publicado, um retrato imutável (versão) é gravado. Execuções que estiverem aguardando em um bloco `Delay` sempre continuam até o fim na versão em que começaram, mesmo que você edite e publique alterações depois.
* **Diferença de datas e tempos (`date_diff`):**
  * **Dias:** compara a diferença em dias corridos no fuso horário da empresa em relação à data de hoje.
  * **Minutos e Horas:** compara a diferença exata de tempo em relação ao instante atual, permitindo avisos imediatos antes ou depois de agendamentos e cadastros.
* **Variáveis dinâmicas:** na barra inferior do editor, clique na aba **Variáveis** para visualizar e copiar marcadores compatíveis com o gatilho ou busca escolhida (ex.: `{{contact.name}}`, `{{appointment.date}}`, `{{appointment.start_time}}`, `{{service.name}}`).
* **Modo execução (Auditoria visual):** na barra inferior, aba **Execuções**, selecione qualquer execução recente para destacar no próprio canvas o caminho exato que o cliente percorreu e o status de cada bloco.

---

## 5. Dúvidas Frequentes & Resolução de Problemas

* **Por que a validação bloqueou meu fluxo agendado dizendo que o bloco exige um contato?**
  Fluxos iniciados por **Agenda** ou **Manual** começam sem um cliente específico no contexto. Para usar blocos como `Enviar WhatsApp (Template)` depois deles, conecte primeiro um bloco **Buscar contatos** ou **Buscar agendamentos** utilizando a saída **Para cada**.
* **Editei um fluxo no canvas, mas o envio em produção ainda usou a versão anterior. Por quê?**
  O botão **Salvar rascunho** apenas guarda seu trabalho de edição. Para que os novos disparos passem a usar as alterações, clique em **Publicar**.
* **Por que o bloco de Private Reply no Instagram exibe aviso de janela de 7 dias?**
  A API oficial da Meta permite enviar apenas uma DM de resposta privada por comentário e dentro do prazo máximo de 7 dias após o comentário original. Se houver um bloco `Aguardar (Delay)` somando mais de 7 dias antes da DM, o editor emite um alerta preventivo.
* **Como evitar disparo duplicado em agendamentos recorrentes (ex.: a cada 5 minutos)?**
  O motor utiliza chaves de idempotência por horário agendado e registro encontrado, e você também pode aplicar uma tag no final do fluxo (ou filtrar pelo status/confirmação no bloco de busca) para garantir que um mesmo cliente não receba o mesmo lembrete repetidamente.
* **O fluxo de Slack não dispara. O que checar?**
  Confirme que o workspace está **Ativo** em Canais, que o fluxo está **Publicado**, que a palavra-chave aparece no texto da DM/menção e que a superfície (DM vs menção) corresponde ao que o cliente fez.
