# Diretrizes e Índice da Documentação de Produto

Este diretório contém os artigos da documentação de produto da plataforma, estruturados para consumo dual:
1. **Público Web:** Renderização estática em Help Center / Central de Ajuda para lojistas e operadores.
2. **Agentes de IA:** Indexação semântica e contextual para consumo via Tools (ex: `GetPlatformHelpTool` / Copilot).

---

## 📌 Regras de Redação & Estilo

1. **Agnóstico de Marca (White-Label):**
   * **NÃO** utilizar o nome específico da marca/empresa no corpo dos textos ou títulos.
   * Utilizar sempre termos neutros e universais: *"a plataforma"*, *"o painel"*, *"o sistema"*, *"o aplicativo"*.
   * Isso evita retrabalho durante fases de rebranding ou em caso de parcerias white-label.

2. **Frontmatter Obrigatório em cada Artigo:**
   Cada arquivo `.md` deve iniciar com o cabeçalho YAML contendo:
   ```yaml
   ---
   id: identificador-unico-do-artigo
   title: "Título Claro e Orientado à Ação"
   slug: /modulo/submodulo/slug-do-artigo
   category: "Nome da Categoria no Menu"
   audience: [merchant, admin, gestor, operador]
   module_key: feature_module_key_opcional # se depender de módulo/feature flag
   summary: "Resumo executivo de 1 parágrafo para o Agente de IA citar em respostas rápidas."
   keywords: ["termo1", "termo2", "sinonimo"]
   panel_path: "/company/{tenant}/caminho/no/painel"
   related_features: ["feature_1", "feature_2"]
   updated_at: "YYYY-MM-DD"
   ---
   ```

3. **Estrutura Padrão dos Artigos:**
   * **1. Pré-requisitos:** O que é necessário antes de começar.
   * **2. Onde Acessar no Painel:** Caminho exato de navegação no menu.
   * **3. Passo a Passo Prático:** Guias numerados com nomes literais de botões, modais e abas.
   * **4. Configurações & Regras:** Comportamentos automáticos e opções disponíveis.
   * **5. Dúvidas Frequentes & Resolução de Problemas (FAQ / Troubleshooting):** Soluções para erros comuns e perguntas frequentes.

---

## 🗂️ Índice de Artigos da Base de Conhecimento

### 🚀 Começando & Visão Geral
* [Visão Geral da Plataforma e Guia de Primeiros Passos (Get Started)](comecando/primeiros-passos.md)

### ⚡ Automações & Fluxos
* [Automações e Fluxos em Canvas (WhatsApp, Agendamentos, Instagram e Slack)](automacoes/fluxos-de-automacao.md)

### 💬 Comunicação & WhatsApp
* [Como Conectar o Slack e Atender pelo Inbox](comunicacao/como-conectar-slack.md)
* [Como Configurar Atribuição Automática, Pool e Realocação no Inbox](comunicacao/atribuicao-e-pool-de-atendimento.md)
* [Como Conectar o WhatsApp da sua Empresa (Embedded Signup)](whatsapp/como-conectar-whatsapp.md)
* [Canal de WhatsApp Restrito (Exclusivo para Equipe e IA Interna)](whatsapp/canal-restrito-para-equipe.md)
* [Como Configurar o Agente de IA para Atendimento no WhatsApp](whatsapp/agente-ia-atendimento.md)
* [Modelos de Mensagens (Templates da Meta) e Réguas de Comunicação](whatsapp/templates-e-reguas-meta.md)
* [Central de Atendimento e Caixa de Entrada Omnichannel](whatsapp/central-de-atendimento-inbox.md)
* [Como Criar e Disparar Campanhas de Mensagens em Massa no WhatsApp](whatsapp/campanhas-whatsapp.md)

### 🎁 Fidelidade & Retenção
* [Como Criar e Gerenciar Cartões de Carimbos Digitais](fidelidade/cartoes-de-carimbos.md)
* [Como Configurar e Operar o Programa de Cashback](fidelidade/programa-de-cashback.md)
* [Como Configurar o Programa de Pontos e Recompensas](fidelidade/programa-de-pontos.md)
* [Como Criar Níveis e Categorias VIP de Clientes (Tiers)](fidelidade/niveis-de-clientes.md)
* [Como Gerar e Imprimir o QR Code de Balcão](fidelidade/qr-code-de-balcao.md)
* [Como Funciona o Portal do Cliente (Página de Fidelidade)](fidelidade/portal-do-cliente.md)

### 🛒 Vendas & Frente de Caixa
* [Como Operar a Frente de Caixa (PDV Balcão)](vendas/pdv-balcao.md)
* [Como Utilizar o PDV Fidelidade (Pontuação sem Carrinho)](vendas/pdv-fidelidade.md)
* [Como Criar e Gerenciar Orçamentos, Pedidos e Encomendas](vendas/orcamentos-e-pedidos.md)
* [Como Gerenciar Contatos e a Base de Clientes](vendas/gestao-de-contatos.md)

### 💰 Financeiro & Comissões
* [Como Gerenciar Movimentações Financeiras e Fluxo de Caixa](financeiro/transacoes-e-fluxo-de-caixa.md)
* [Como Configurar e Operar o Comissionamento de Vendas e Atendimentos](financeiro/comissoes-e-equipe.md)
* [Como Configurar Formas de Pagamento e Taxas de Operação](financeiro/formas-de-pagamento.md)

### 📦 Catálogo & Estoque
* [Como Cadastrar Produtos, Variações (SKUs) e Estoque](catalogo/produtos-e-variacoes.md)
* [Como Cadastrar Serviços, Duração e Capacidade no App](catalogo/servicos.md)
* [Como Criar Combos e Pacotes Híbridos (Produtos + Serviços)](catalogo/combos-e-pacotes.md)

### 📅 Agenda & Agendamentos
* [Como Configurar e Gerenciar a Agenda de Atendimentos](agendamentos/configuracao-da-agenda.md)
* [Como Configurar Capacidade Compartilhada (Várias Reservas no Mesmo Horário)](agendamentos/capacidade-compartilhada.md)
* [Dias e Horários do Serviço, Eventos da Agenda e Links de Agendamento](agendamentos/links-de-agendamento-e-eventos.md)
* [Como Conectar a Agenda ao Google Calendar (Google Agenda)](agendamentos/integracao-google-calendar.md)

### 🏷️ Marketing & Ofertas
* [Como Criar Promoções e Calendário de Ofertas (O Que Vale Hoje)](marketing/promocoes-e-calendario-de-ofertas.md)
* [Como Criar e Gerenciar Cupons de Desconto](marketing/cupons-de-desconto.md)
* [Como Configurar o Mini-Site e Vitrine Digital da sua Loja](marketing/mini-site-vitrine.md)
* [Como Criar o Logo com IA e Montar o Brand Kit da sua Marca](marketing/logo-e-brand-kit.md)
* [Como Usar a Biblioteca de Mídia, Pastas e Arquivos no App e no Painel](marketing/biblioteca-de-midia.md)

### 🤖 Inteligência Artificial
* [Como Utilizar o Copiloto de Inteligência Artificial para Gestão](ia/copilot-do-gestor.md)
* [Como Criar ou Melhorar Fotos com IA sem Sair do Cadastro](ia/imagem-express.md)

### 📋 Operação & Tarefas
* [Como Gerenciar Tarefas, Quadros e Subtarefas da Equipe e Agentes de IA](operacao/tarefas.md)

### ⚙️ Configurações & Gestão da Empresa
* [Configuração Inicial (Onboarding) e Dados da Empresa](configuracoes/onboarding-e-dados-da-empresa.md)
* [Como Gerenciar a Equipe, Cargos, Permissões e Horários de Atendimento](configuracoes/equipe-e-permissoes.md)
* [Como Utilizar a Central de Notificações e Configurar Alertas](configuracoes/central-de-notificacoes.md)
* [Como Gerenciar Módulos e Recursos Habilitados na Empresa](configuracoes/modulos-e-feature-flags.md)
