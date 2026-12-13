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
updated_at: "2026-12-13"
---

# Como Configurar o Agente de IA para Atendimento no WhatsApp

Com o módulo de **Agentes de IA**, você pode conectar um assistente inteligente diretamente ao canal de WhatsApp da sua empresa. O agente é capaz de responder mensagens em linguagem natural, consultar o catálogo de produtos/serviços, verificar promoções vigentes e transferir para atendentes humanos quando necessário.

---

## 1. Pré-requisitos

1. **Canal de WhatsApp Conectado:** O canal deve estar ativo em `Comunicação > Canais`.
2. **Módulo de Agentes de IA Ativo:** O recurso deve estar habilitado no plano da sua empresa.
3. **Agente Criado ou Selecionado:** Deve existir ao menos um agente configurado na empresa ou disponível no catálogo de agentes da plataforma.

---

## 2. Onde Acessar no Painel

1. Acesse o menu lateral: **Comunicação > Canais**.
2. Localize o canal de **WhatsApp** desejado na lista e clique em **Editar** (ou no ícone de lápis).
3. Clique na aba **IA & Conversas** no topo do formulário.

---

## 3. Passo a Passo de Configuração

1. **Habilitar Agente de IA:**
   * Ative a opção **Habilitar Agente de IA**.
2. **Selecionar o Agente de IA:**
   * No campo **Agente de IA**, selecione qual agente será responsável pelas respostas deste canal (ex: *Atendente de Loja*, *Agente de Agendamentos*).
3. **Ajustar o Buffer de Resposta (segundos):**
   * Defina o tempo de espera (em segundos) que a IA aguardará antes de começar a responder (valor recomendado: entre **5 e 15 segundos**).
   * *Por que isso é importante?* Quando um cliente envia várias mensagens curtas seguidas (ex: *"Olá"*, *"Tudo bem?"*, *"Queria saber o preço da pizza"*), o buffer permite que a IA agrupe todas as mensagens em um único bloco de contexto, gerando uma resposta coesa e economizando chamadas de processamento.
4. **Permitir áudio (e outras mídias) para a IA:**
   * Na seção **Mídia da IA**, mantenha **Permitir áudio** ativo para que áudios/notas de voz do WhatsApp sejam transcritos e entendidos pelo agente.
   * Imagens, documentos e vídeo têm toggles separados (desligados por padrão).
5. **Salvar Alterações:**
   * Clique em **Salvar alterações** no rodapé da página.

---

## 4. Como a IA Funciona no Dia a Dia

* **Recebimento de Mensagens:** Assim que um cliente envia uma mensagem no WhatsApp, o sistema inicia a contagem do buffer de resposta.
* **Consulta de Ferramentas (Tools):** A IA consulta as informações da sua loja em tempo real (produtos disponíveis, horários de funcionamento, ofertas ativas, regras de fidelidade, **vagas da agenda**).
* **Agendamento:** o agente só oferece horários livres. Se o serviço tiver [capacidade compartilhada](../agendamentos/capacidade-compartilhada.md), ele pergunta quantas pessoas/lugares e só mostra faixas com vaga. Serviços sem profissional (rodízio, evento) são marcados sem escolher colaborador.
* **Transbordo para Atendimento Humano:** Caso o cliente solicite falar com uma pessoa ou a IA identifique que a dúvida foge do escopo, ela pode transferir a conversa para a fila de atendimento humano na Caixa de Entrada.
* **Pausa Automática na Intervenção:** Se um atendente humano intervir e enviar uma mensagem manual pelo painel, as respostas automáticas da IA são pausadas para não gerar respostas duplicadas ou conflitantes.

---

## 5. Dúvidas Frequentes (FAQ)

### O agente pode falar sobre produtos que não estão no meu catálogo?
* Não. O agente é instruído com guardrails estritos e utiliza as ferramentas integradas ao banco de dados da sua empresa para garantir que preços, disponibilidade e regras estejam sempre fiéis ao cadastro.

### Como desativo a IA temporariamente?
* Acesse `Comunicação > Canais > Editar Canal > aba IA & Conversas`, desmarque a opção **Habilitar Agente de IA** e salve. As mensagens passarão a chegar diretamente para os operadores humanos.
