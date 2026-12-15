---
id: whatsapp-agente-ia-atendimento
title: "Como Configurar o Agente de IA para Atendimento no WhatsApp"
slug: /comunicacao/whatsapp/agente-ia-atendimento
category: "Comunicação & WhatsApp"
audience: [merchant, admin, gestor]
module_key: ai_agent
summary: "Aprenda a habilitar e vincular um Agente de IA ao canal de WhatsApp para atender clientes automaticamente, tirar dúvidas de produtos/serviços e realizar agendamentos."
keywords: ["agente ia", "inteligencia artificial", "atendimento automatico", "whatsapp ia", "buffer de resposta", "robo de atendimento"]
panel_path: "/company/{tenant}/channels"
related_features: ["whatsapp", "ai_studio", "copilot"]
updated_at: "2026-12-14"
---

# Como Configurar o Agente de IA para Atendimento no WhatsApp

Com o módulo de **Agentes de IA**, você pode conectar um assistente inteligente diretamente ao canal de WhatsApp da sua empresa. O agente é capaz de responder mensagens em linguagem natural, consultar o catálogo de produtos/serviços, verificar promoções vigentes e transferir para atendentes humanos quando necessário.

---

## 1. Pré-requisitos

1. **Canal de WhatsApp conectado:** ativo no aplicativo (**Apps > Integrações > WhatsApp**) ou em `Comunicação > Canais` no painel legado.
2. **Módulo de Agentes de IA ativo** no plano da empresa.
3. **Agente criado ou selecionado** na empresa ou no catálogo da plataforma.

---

## 2. Onde Acessar

### No aplicativo (recomendado)
1. Abra **Apps > Integrações > WhatsApp**.
2. Toque no número conectado.
3. Na seção de **Agente de IA** / atendimento, habilite o agente e escolha quem responde.

### No painel web (legado)
1. **Comunicação > Canais** → editar o WhatsApp → aba **IA & Conversas**.

---

## 3. Passo a Passo de Configuração

1. **Habilitar Agente de IA** e selecione o agente (ex.: *Atendente de Loja*).
2. **Buffer de resposta (segundos):** recomendado entre **5 e 15**. Agrupa mensagens curtas seguidas em um único contexto antes da IA responder.
3. **Mídia da IA:** mantenha **áudio** ativo para transcrever notas de voz; imagens, documentos e vídeo têm toggles separados (desligados por padrão).
4. **Salve** (no app a alteração persiste ao alterar os controles; no painel, use **Salvar alterações**).
5. Opcional: configure **Atribuição** do canal (pool e realocação do inbox) para quando a IA estiver desligada ou após o transbordo humano — [Atribuição e pool](../comunicacao/atribuicao-e-pool-de-atendimento.md).

---

## 4. Como a IA Funciona no Dia a Dia

* **Recebimento de Mensagens:** Assim que um cliente envia uma mensagem no WhatsApp, o sistema inicia a contagem do buffer de resposta.
* **Consulta de Ferramentas (Tools):** A IA consulta as informações da sua loja em tempo real (produtos disponíveis, horários de funcionamento, ofertas ativas, regras de fidelidade, **vagas da agenda**).
* **Agendamento:** o agente só oferece horários livres. Se o serviço tiver [capacidade compartilhada](../agendamentos/capacidade-compartilhada.md), ele pergunta quantas pessoas/lugares e só mostra faixas com vaga. Serviços sem profissional (rodízio, evento) são marcados sem escolher colaborador.
* **Transbordo para atendimento humano:** se o cliente pedir uma pessoa ou a IA sair do escopo, a conversa vai para a equipe. O responsável escolhido respeita o **pool** e a estratégia do canal ([Atribuição e pool](../comunicacao/atribuicao-e-pool-de-atendimento.md)).
* **Pausa na intervenção:** se um humano enviar mensagem pelo painel ou pelo app, as respostas automáticas da IA pausam nessa conversa.
* **Auto-atribuir na criação** só roda com a **IA desligada**. Com a IA ligada, a distribuição humana entra no transbordo ou ao assumir manualmente.

---

## 5. Dúvidas Frequentes (FAQ)

### O agente pode falar sobre produtos que não estão no meu catálogo?
* Não. O agente é instruído com guardrails estritos e utiliza as ferramentas integradas ao banco de dados da sua empresa para garantir que preços, disponibilidade e regras estejam sempre fiéis ao cadastro.

### Como desativo a IA temporariamente?
* No **aplicativo:** Integrações → WhatsApp → número → desligue o Agente de IA.
* No painel legado: `Comunicação > Canais > Editar > IA & Conversas`, desmarque **Habilitar Agente de IA** e salve.
* Com a IA desligada, as mensagens vão para a equipe; se **Atribuir automaticamente** estiver ligado, alguém do pool recebe a conversa na hora.
