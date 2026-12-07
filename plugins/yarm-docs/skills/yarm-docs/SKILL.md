---
name: yarm-docs
description: Consulta a documentação pública de produto da Yarm (Central de Ajuda) via MCP — o que é a plataforma, como configurar módulos e como operar no dia a dia.
---

# Yarm Docs

## O que é a Yarm

A Yarm é um SaaS para negócios locais: WhatsApp oficial (Meta), atendimento omnichannel, fidelidade (carimbos, pontos, cashback), PDV, agenda, catálogo, automações e Copilot de IA para o gestor. O conteúdo deste plugin é **somente leitura** da documentação de produto (white-label: “a plataforma” / “o painel”).

## Quando usar

Use as tools do MCP `yarm-docs` quando o usuário perguntar **como fazer** algo na plataforma, onde fica no painel, pré-requisitos, FAQ ou troubleshooting de features (WhatsApp, fidelidade, PDV, agenda, marketing, etc.).

Não invente passos: busque e leia o artigo.

## Tools

1. `search_docs` — comece por aqui (`query`, `limit` opcional).
2. `get_doc` — leia o artigo completo pelo `slug` retornado na busca.
3. `list_categories` — visão do índice quando a pergunta for ampla (“o que a plataforma cobre?”).

## Como responder

- Resuma o guia em passos claros; cite o slug ou a URL pública `/ajuda/{slug}` quando útil.
- Se vários artigos baterem, escolha o mais específico e mencione os relacionados.
- Se nada relevante aparecer na busca, diga que não há artigo e sugira reformular — não fabrique UI ou menus.

## Limites

- Sem autenticação: só documentação pública, sem dados da conta do cliente.
- Não executa ações no painel; para operar a conta use as ferramentas/agentes da própria Yarm.
