# Plugin Yarm Copilot

Pacote Claude-compatible: MCP Streamable HTTP autenticado + skill de uso das tools do Copilot de equipe.

## Instalar (Claude Code)

Com marketplace deste repositório:

```bash
claude plugin marketplace add yarm-si/doc
claude plugin install yarm-copilot@yarm-docs-marketplace
```

Ou, numa sessão:

```bash
claude --plugin-dir ./plugins/yarm-copilot
```

Na primeira conexão o cliente abre o OAuth da Yarm (escolha da empresa).

## Cursor (OAuth)

```json
{
  "mcpServers": {
    "yarm-copilot": {
      "url": "https://yarm.com.br/mcp/copilot"
    }
  }
}
```

## Cursor / Claude Code (token pessoal)

No painel: **Inteligência Artificial → Yarm Copilot MCP** → criar token.

```json
{
  "mcpServers": {
    "yarm-copilot": {
      "url": "https://yarm.com.br/mcp/copilot",
      "headers": {
        "Authorization": "Bearer yarm_mcp_…"
      }
    }
  }
}
```

## ChatGPT

Onde houver conector MCP remoto, use a URL `https://yarm.com.br/mcp/copilot`. O fluxo OAuth pede login e escolha da empresa.

## Conteúdo

- `.mcp.json` — Streamable HTTP (OAuth no cliente)
- `skills/yarm-copilot/SKILL.md` — regras de uso e confirmação
- Endpoint: `https://yarm.com.br/mcp/copilot`
