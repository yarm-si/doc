---
name: yarm-copilot
description: Opera a loja na Yarm via MCP autenticado — agenda, contatos, vendas, financeiro, catálogo e demais tools do Copilot de equipe, com o papel do usuário.
---

# Yarm Copilot

## O que é

O MCP `yarm-copilot` expõe as **mesmas tools** do Copilot de equipe do painel Yarm. A conexão é feita por OAuth: o login na Yarm escolhe **uma empresa** e vale para **o usuário que autorizou**. Permissões seguem o mapa de papel do painel.

## Quando usar

Use quando o usuário pedir para **consultar ou alterar dados da loja** (clientes, agenda, catálogo, vendas, tarefas, WhatsApp, etc.) e o MCP estiver conectado.

Para dúvidas de “como fazer no painel”, prefira o plugin `yarm-docs` (documentação pública).

## Conexão

Antes de chamar qualquer tool, confirme que as tools do `yarm-copilot` estão disponíveis no cliente.

Se não estiverem, peça ao usuário para conectar o conector `yarm-copilot` pela tela de conectores do próprio cliente (URL `https://yarm.com.br/mcp/copilot`). O cliente abre o login da Yarm: o usuário escolhe a empresa e clica em Autorizar.

Se uma tool responder erro de autenticação (`401`, `Unauthorized` ou `invalid_token`), peça para reconectar o conector pelo mesmo fluxo. Não peça token, senha nem header.

## Regras

1. A empresa vem da autorização OAuth — **nunca** invente outro `company_id` nem peça para trocar de empresa dentro da tool. Para outra empresa, o usuário reautoriza.
2. Não invente IDs, preços, horários ou nomes: use o que as tools devolverem.
3. Se a tool responder `confirmation_required` ou pedir `confirmed=true`, mostre o resumo e só chame de novo depois do “sim” explícito do usuário.
4. Se responder `code: forbidden` ou `error`, diga que o perfil não tem acesso e oriente o proprietário/admin — não tente contornar.
5. Não revele tokens, códigos de autorização nem detalhes internos de autenticação.
