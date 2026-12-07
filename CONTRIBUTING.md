# Contribuindo com a documentação de produto

Este repositório é a **fonte de verdade** dos artigos da Central de Ajuda e do MCP público de docs.

## Regras

1. White-label: use “a plataforma”, “o painel” — não cite marcas no corpo.
2. Todo artigo `.md` (exceto este arquivo e o README) precisa de frontmatter YAML (`id`, `title`, `slug`, `category`, `summary`, `keywords`, `updated_at`, …). Ver `README.md`.
3. Abra PRs contra `main`. Não é necessário acesso ao monorepo da aplicação.

## Após o merge

A aplicação consome este repo via git submodule em `docs/product`. Engenharia atualiza o ponteiro do submodule no deploy/PR correspondente.
