# Plugin Yarm Docs

Pacote Claude-compatible: MCP HTTP público + skill de uso da documentação de produto.

## Instalar (Claude Code)

Com marketplace deste repositório:

```bash
claude plugin marketplace add yarm-si/doc
claude plugin install yarm-docs@yarm-docs-marketplace
```

Ou, numa sessão:

```bash
claude --plugin-dir ./plugins/yarm-docs
```

## Cursor / outros clientes MCP

Adicione o servidor remoto (sem API key):

```json
{
  "mcpServers": {
    "yarm-docs": {
      "url": "https://yarm.com.br/mcp/product-docs"
    }
  }
}
```

Instruções e tools: https://yarm.com.br/ajuda/mcp

## Conteúdo

- `.mcp.json` — Streamable HTTP para `list_categories`, `search_docs`, `get_doc`
- `skills/yarm-docs/SKILL.md` — o que é a Yarm e como consultar a doc
