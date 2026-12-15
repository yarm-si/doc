---
id: whatsapp-canal-restrito-para-equipe
title: "Como Configurar Canal de WhatsApp Restrito (Exclusivo para Equipe e Agentes de IA Internos)"
slug: /comunicacao/whatsapp/canal-restrito-para-equipe
category: "Comunicação & WhatsApp"
audience: [merchant, admin, gestor]
module_key: null
summary: "Aprenda a restringir o acesso a um canal de WhatsApp para que apenas colaboradores, departamentos específicos ou usuários autorizados possam interagir. Ideal para criar canais de IA interna ou linhas de testes."
keywords: ["canal restrito", "whatsapp fechado", "ia interna", "canal de testes", "controle de acesso", "gate whatsapp", "whatsapp equipe"]
panel_path: "/company/{tenant}/channels"
related_features: ["whatsapp", "ai_agent", "team"]
updated_at: "2026-12-14"
---

# Como Configurar Canal de WhatsApp Restrito (Exclusivo para Equipe e Agentes de IA Internos)

Por padrão, os canais de WhatsApp na plataforma operam em modo **Aberto** (*Open*), permitindo que qualquer cliente envie mensagens e seja atendido.

No entanto, a plataforma possui um recurso avançado de **Controle de Acesso de Entrada (Inbound Access Gate)**, que permite transformar qualquer número de WhatsApp em uma **linha privada e fechada**, onde apenas pessoas autorizadas conseguem interagir.

> **Não confundir com o pool de atribuição.** O modo restrito decide **quem pode mandar mensagem para o número**. O pool (regra do **inbox por canal**, configurada no aplicativo em **Atribuição**) decide **quem da equipe pode ser dono** da conversa. Veja [Atribuição, pool e realocação](../comunicacao/atribuicao-e-pool-de-atendimento.md).

---

## 🎯 Principais Casos de Uso

```mermaid
graph TD
    A[Canal de WhatsApp Restrito] --> B[Caso 1: Assistente de IA para a Equipe Interna]
    A --> C[Caso 2: Ambiente de Homologação e Testes]
    A --> D[Caso 3: Linha Fechada para Departamentos ou Gerência]
```

### 1. Canal de Agente de IA para Colaboradores (Assistente Interno)
* **Cenário:** Você deseja disponibilizar um número de WhatsApp exclusivo para que os funcionários da sua empresa tirem dúvidas operacionais no dia a dia com uma IA especializada.
* **Exemplos de perguntas dos funcionários:**
  * *"Qual é o procedimento para devolução de mercadoria?"*
  * *"Temos estoque da peça X na filial centro?"*
  * *"Qual é a tabela de preços e regras de comissão deste mês?"*
  * *"Como emitir uma nota fiscal complementar?"*
* **Benefício:** Apenas os membros da sua equipe conseguem falar com o assistente inteligente; clientes externos que tentarem mandar mensagem para esse número não terão acesso e não consumirão recursos da empresa.

### 2. Linha de Homologação e Testes Privados
* **Cenário:** Antes de lançar um novo número ou novo agente de IA para o público geral, você quer que apenas os administradores ou equipe de marketing testem as respostas no WhatsApp real sem risco de clientes entrarem na conversa.

### 3. Canal Exclusivo de Comunicação com a Gerência / Diretoria
* **Cenário:** Linha de WhatsApp restrita apenas para sócios, gerentes ou líderes de departamento trocarem informações ou acionarem comandos da plataforma.

---

## ⚙️ Como Configurar o Acesso Restrito no Painel

### Passo 1: Garantir que a Equipe Possua Telefone Cadastrado
Para que o sistema reconheça os membros autorizados:
1. Acesse **Equipe > Membros** (ou **Configurações > Usuários**).
2. Certifique-se de que os colaboradores possuem o campo **Telefone / WhatsApp com DDD** devidamente preenchido em seus cadastros e estejam com status **Ativo**.

### Passo 2: Configurar o Modo de Acesso no Canal
1. Acesse **Comunicação > Canais**.
2. Clique em **Editar** no canal de WhatsApp desejado.
3. Na seção **Controle de Acesso / Modo de Entrada**, você encontrará duas opções:
   * **Aberto (Padrão):** Qualquer pessoa que enviar mensagem é recebida no CRM e no atendimento.
   * **Restrito (Linha Fechada):** Apenas remetentes autorizados conseguem interagir.
4. Selecione a opção **Restrito**.

### Passo 3: Escolher o Escopo de Acesso Permitido
Ao selecionar o modo **Restrito**, escolha quem tem permissão para enviar mensagens:

| Escopo de Acesso | Quem Pode Interagir |
| :--- | :--- |
| **Todos os Membros Ativos** | Qualquer funcionário cadastrado e ativo na empresa cujo telefone coincida com o remetente. |
| **Por Departamentos** | Apenas colaboradores vinculados aos setores selecionados (ex: apenas setor *Vendas* ou *Operação*). |
| **Por Usuários Específicos** | Apenas as pessoas selecionadas nominalmente na lista (ex: apenas os administradores *Carlos* e *Mariana*). |

5. Clique em **Salvar Alterações**.

---

## 🔒 Como Funciona a Proteção na Prática (Gate de Segurança)

Quando uma mensagem chega ao WhatsApp do canal restrito:

```
Mensagem recebida no WhatsApp
             ↓
O número do remetente pertence a um membro autorizado?
     ├── SIM → Processa normalmente (Cria/atualiza conversa, aciona IA ou fila humana)
     └── NÃO → BLOQUEIO IMEDIATO NA PORTA DE ENTRADA
```

* **Remetente Não Autorizado:**
  * O sistema **rejeita a mensagem silenciosamente** na porta de entrada (*gate*).
  * **Não cria contato** no CRM de clientes.
  * **Não abre conversa** na Caixa de Entrada.
  * **Não aciona o Agente de IA** (protegendo o consumo de tokens e a privacidade das informações).
  * Registra um evento de auditoria de segurança no log do sistema.
* **Remetente Autorizado:**
  * O sistema reconhece o colaborador automaticamente (mesmo com variações de nono dígito do Brasil `55DD9...` ou `55DD...`) e dá seguimento à conversa com o Agente de IA ou com o painel.

---

## 💡 Dica Pro: Vinculando o Agente de IA ao Canal Restrito

1. No canal configurado como **Restrito**, vá até a aba **IA & Conversas**.
2. Ative o **Agente de IA** e selecione o agente com o prompt e ferramentas internas (ex: *Assistente de Procedimentos Internos*).
3. Pronto! Seus colaboradores agora têm um assistente de IA corporativo no próprio WhatsApp de bolso para tirar dúvidas em tempo real!
