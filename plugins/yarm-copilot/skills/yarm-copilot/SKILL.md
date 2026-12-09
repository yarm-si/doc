---
name: yarm-copilot
description: Opera a loja na Yarm via MCP autenticado — agenda, contatos, vendas, financeiro, catálogo e demais tools do Copilot de equipe, com o papel do usuário.
---

# Yarm Copilot

## O que é

O MCP `yarm-copilot` expõe as **mesmas tools** do Copilot de equipe do painel Yarm. O token (OAuth ou pessoal) vale para **uma empresa** e **um usuário**. Permissões seguem o mapa de papel do painel.

## Quando usar

Use quando o usuário pedir para **consultar ou alterar dados da loja** (clientes, agenda, catálogo, vendas, tarefas, WhatsApp, etc.) e o MCP estiver conectado.

Para dúvidas de “como fazer no painel”, prefira o plugin `yarm-docs` (documentação pública).

## Regras

1. A empresa vem do token — **nunca** invente outro `company_id` nem peça para trocar empresa na tool.
2. Não invente IDs, preços, horários ou nomes: use o que as tools devolverem.
3. Se a tool responder `confirmation_required` ou pedir `confirmed=true`, mostre o resumo e só chame de novo depois do “sim” explícito do usuário.
4. Se responder `code: forbidden` ou `error`, diga que o perfil não tem acesso e oriente o proprietário/admin — não tente contornar.
5. Não revele o token, o Bearer nem detalhes internos de autenticação.

## Autenticação

- **Claude.ai / ChatGPT / Cursor (OAuth):** a URL `https://yarm.com.br/mcp/copilot` sem header dispara o login da Yarm.
- **Claude Code / Cursor (token):** gere o token em Inteligência Artificial → Yarm Copilot MCP no painel e use `Authorization: Bearer yarm_mcp_…`.
