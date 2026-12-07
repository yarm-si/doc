---
id: whatsapp-como-conectar
title: "Como Conectar o WhatsApp da sua Empresa"
slug: /comunicacao/whatsapp/como-conectar
category: "Comunicação & WhatsApp"
audience: [merchant, admin, gestor]
module_key: null
summary: "Guia passo a passo para conectar o WhatsApp da sua loja à plataforma via Meta Oficial (Embedded Signup), escolhendo entre Com coexistência (usar no celular e no painel) ou Sem coexistência (apenas no painel), além de como gerar um domínio gratuito na hora caso precise de site para criar o Portfólio da Meta."
keywords: ["whatsapp", "conectar whatsapp", "meta", "whatsapp business", "coexistência", "cloud api", "canais", "atendimento", "portfólio meta", "site para meta"]
panel_path: "/company/{tenant}/support/channels/whatsapp/connect"
related_features: ["ai_agent", "message_templates", "inbox", "balcao_qr", "website"]
updated_at: "2026-11-27"
---

# Como Conectar o WhatsApp da sua Empresa

A plataforma permite conectar o número oficial do seu WhatsApp Business diretamente ao sistema através da integração oficial da **Meta (Cloud API / Embedded Signup)**.

Após a conexão, você poderá centralizar atendimentos na caixa de entrada, automatizar respostas com **Agentes de IA**, disparar réguas de mensagens de fidelidade/agendamentos e disponibilizar o link para clientes.

---

## 1. Pré-requisitos

Antes de iniciar, certifique-se de ter:
1. **Uma conta no Facebook.** Se a empresa já tiver um **Portfólio Empresarial da Meta**, essa pessoa precisa ser administradora dele. Se ainda não tiver, é possível criar o portfólio e a conta do WhatsApp Business durante o próprio fluxo de conexão.
2. **Um site ativo (quando for criar um novo Portfólio da Meta):** ao criar um Portfólio Empresarial novo, a Meta exige o endereço de um site válido.
   * **Não tem site ainda?** Se o módulo de **Site** estiver liberado e ativo para o seu plano, a própria tela de conexão exibe um banner com o botão **Gerar meu domínio agora** (você também pode criar em **Marketing > Site**). O subdomínio personalizado entra no ar imediatamente com a sua logo/nome da empresa e uma página de *"Site em preparação"*, pronta para ser informada na Meta.
3. **Um número de telefone** que consiga receber SMS ou ligação.
4. **Sem coexistência (apenas no painel):** um número que não esteja em uso no WhatsApp pessoal ou no app WhatsApp Business.
5. **Com coexistência (no celular e no painel):** o aplicativo **WhatsApp Business** (versão `2.24.17` ou mais recente) aberto nesse celular durante a conexão para confirmar o código.

---

## 2. Onde Acessar no Painel

No menu lateral do painel da sua empresa:
1. Acesse **Comunicação > Canais** (ou clique no atalho de WhatsApp).
2. Clique no botão **Conectar Canal** (ou **+ Novo Canal**).
3. Selecione o card **WhatsApp Business**.
4. Você será direcionado para a tela de conexão (`Comunicação > Canais > Conectar WhatsApp`).

---

## 3. Escolhendo o Modo de Conexão

Na tela de conexão, você pode escolher entre a **Configuração rápida** (via Meta Oficial) ou a **Integração manual para desenvolvedores**:

```mermaid
graph TD
    A[Conectar WhatsApp] --> B{Qual é o seu objetivo?}
    B -->|Manter o app WhatsApp Business no celular| C[Oficial · Com coexistência - Recomendado]
    B -->|Usar apenas no painel sem celular| D[Oficial · Sem coexistência - Nuvem Exclusiva]
    B -->|Desenvolvedor / API Própria| E[Integração manual para desenvolvedores]
```

### Opção A: Configuração Rápida (Meta Oficial)

Se você ainda não tem site e o módulo de Site estiver disponível no seu plano, clique em **Gerar meu domínio agora** no banner exibido acima dos cards antes de abrir a janela da Meta — o link ficará pronto para copiar com 1 clique.

Em seguida, escolha uma das duas modalidades oficiais:

#### 1. Oficial · Com coexistência
* **Para quem serve:** Lojistas que desejam continuar respondendo mensagens pelo aplicativo do WhatsApp Business no celular físico e, ao mesmo tempo, ter as conversas sincronizadas no sistema com IA e automações.
* **Vantagem:** Não precisa desinstalar nem desvincular o app do celular.
* **Como fazer:**
  1. Selecione o card **Com coexistência** e clique em **Conectar com coexistência**.
  2. O popup seguro da Meta será aberto.
  3. Faça login na sua conta do Facebook e conceda as permissões solicitadas.
  4. Selecione um Portfólio Empresarial existente (ou crie um novo informando o endereço do seu site) e escolha a conta/número do WhatsApp Business.
  5. Conclua a autorização e confirme no aplicativo WhatsApp Business do celular.
  6. **Assistente de Importação pós-conexão:** logo após conectar, um assistente opcional permite escolher se deseja **importar contatos** salvos no app (de forma silenciosa, sem disparar boas-vindas ou notificações) e **importar conversas recentes** (escolhendo a quantidade de conversas e confirmando o compartilhamento de histórico no celular em até 24h; conversas antigas chegam fechadas e não acionam a IA). Você também pode clicar em **Decidir depois**.

#### 2. Oficial · Sem coexistência (Cloud API Exclusiva)
* **Para quem serve:** Empresas que desejam operar o atendimento 100% pelo painel no computador, sem depender de aparelhos celulares ligados.
* **Atenção:** Uma vez conectado neste modo, o número passa a operar exclusivamente na nuvem e deixa de funcionar no aplicativo de celular.
* **Como fazer:**
  1. Selecione o card **Sem coexistência** e clique em **Conectar sem coexistência**.
  2. Faça login no popup da Meta, selecione ou crie o Portfólio Empresarial e a conta do WhatsApp Business.
  3. Insira o código de verificação recebido via SMS ou ligação.
  4. *Se o número possuir confirmação em duas etapas (PIN):* uma janela na tela solicitará o **PIN de 6 dígitos** cadastrado no WhatsApp Manager. Digite o PIN para concluir o registro.

---

### Opção B: Integração Manual para Desenvolvedores (Avançada)

Se a sua empresa já possui uma WABA e um aplicativo próprio configurados no Meta for Developers:
1. Clique no botão **Integração manual para desenvolvedores** no topo da tela.
2. Preencha os campos obrigatórios:
   * **Nome do Canal:** Nome para identificação interna (ex: *WhatsApp Atendimento Loja 1*).
   * **Número de Telefone:** Número completo com DDI e DDD (ex: `+5511999999999`).
   * **Phone Number ID:** ID do número gerado no WhatsApp Manager (`API Setup`).
   * **Business Account ID (WABA ID):** ID da sua conta comercial do WhatsApp.
   * **API Key (Token de Acesso Permanente):** Token permanente gerado no Meta Developer Console.
3. Clique em **Conectar manualmente**. O sistema validará as credenciais e direcionará para a aba de **Webhook** do canal para finalizar a configuração de recebimento de mensagens.

---

## 4. Configurações Pós-Conexão

Após conectar o canal, você será direcionado para a tela de edição do canal, organizada em abas:

### 1. IA & Conversas
* **Habilitar Agente de IA:** Ative o botão para que o agente responda automaticamente aos clientes e selecione o **Agente de IA** desejado.
* **Buffer de Resposta (segundos):** Tempo de espera (padrão: `10` segundos) antes da IA responder, permitindo agrupar mensagens curtas enviadas em sequência pelo cliente.
* **Mídia da IA:** Controle separado para permitir que a IA entenda **áudio** (transcrição de notas de voz), imagens, documentos e vídeos.
* **Configurações de Atendimento:**
  * **Auto-atribuir conversas:** Distribui novos atendimentos automaticamente entre a equipe (*Round Robin* / revezamento ou aleatório).
  * **Exigir atribuição antes de responder:** Obriga o operador a assumir a conversa antes de responder.
  * **Permitir reabrir conversas fechadas:** Reabre conversas finalizadas quando o contato envia uma nova mensagem.
  * **Responsável pelas respostas do celular (Coexistência):** Define qual membro da equipe recebe o crédito e a atribuição automática quando uma resposta é enviada diretamente pelo app WhatsApp Business no telefone.

### 2. Configurações
* **Atualizar API Key e Testar:** Permite testar a conexão com a API da Meta ou atualizar o token de acesso.
* **Acesso de entrada:** Define se o número opera em modo **Aberto** (qualquer cliente inicia conversa) ou **Restrito** (linha fechada apenas para colaboradores, departamentos ou usuários específicos da equipe).

### 3. Link de conversa
* Disponibiliza um link especial rastreável para compartilhar com seus clientes e contabilizar aberturas de conversa no WhatsApp.

### 4. Modo de conexão do WhatsApp
* Exibe se o canal opera em modo **Clássico** ou **Coexistência** e, no modo Coexistência, mostra o progresso da sincronização de contatos e histórico (além do motivo e botão de reconexão caso a Meta desconecte a sessão).

### 5. Sincronizar Templates de Mensagens
* Na listagem de canais (`Comunicação > Canais`) ou em **Modelos de Mensagens**, utilize a sincronização para importar os templates aprovados pela Meta para réguas automáticas e campanhas.

---

## 5. Dúvidas Frequentes & Resolução de Problemas (Troubleshooting)

### A Meta está pedindo um site para criar meu Portfólio Empresarial, mas eu ainda não tenho site. O que fazer?
* Se o seu plano liberar o módulo de **Site**, você não precisa contratar domínio nem esperar um site ficar pronto:
  1. Na própria tela de **Conectar WhatsApp**, clique em **Gerar meu domínio agora** no banner acima dos cartões (ou crie um site em **Marketing > Site**).
  2. O sistema cria seu subdomínio gratuito e já o publica imediatamente com a sua logo (ou nome da empresa) e uma página de *"Site em preparação"*.
  3. Clique em **Copiar domínio** e cole o endereço no campo de site do formulário da Meta ao criar seu Portfólio Empresarial. Depois, você pode montar o site completo com calma pelo Estúdio.

### O popup do Facebook fechou e não conectou. O que fazer?
* Verifique se o seu navegador bloqueou popups para o domínio da plataforma. Permita popups e tente novamente.
* Certifique-se de que a conta do Facebook conectada possui permissão de Administrador no Portfólio Empresarial da Meta.

### O sistema pediu um PIN de 6 dígitos no modo Sem coexistência. O que é isso?
* É a verificação em duas etapas configurada na Meta para o número.
* Você pode consultar ou redefinir esse PIN em: `Gerenciador da Meta > Contas do WhatsApp > Números de Telefone > Configurações do Número > Verificação em duas etapas`.

### Posso mudar entre Sem coexistência e Com coexistência depois?
* Sim. Basta desconectar o canal ou realizar uma nova conexão escolhendo a modalidade desejada. O histórico de conversas anteriores permanece preservado na plataforma.

### Como testo se a conexão está funcionando?
* Na edição do canal (aba **Configurações**, botão **Testar**) ou na listagem de canais (`Comunicação > Canais`), você pode testar a conexão para confirmar o status ativo junto à API da Meta.
