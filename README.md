# AIdea-Zotero-MCP
A Zotero MCP server with an interactive UI for searching papers, reading PDFs, exporting BibTeX, and human–AI research collaboration.

English | [简体中文](#快速开始)

## Quick Start

You’ll need Zotero Desktop, Node.js 24.13.0 or later, and an AI client that supports local MCP servers. In Zotero, go to **Settings → Advanced** and enable **Allow other applications on this computer to communicate with Zotero**. [Zotero setup instructions](https://www.zotero.org/support/dev/web_api/v3/local_api)

**Ask your AI to set it up**

If your AI can edit your local settings, send it the following message.

```text
Add Zotero MCP to this client’s MCP settings. Use npx -y @aidea-labs/aidea-zotero-mcp to start it.
The project is at https://github.com/aidea-labs/aidea-zotero-mcp.
Once it’s set up, find a paper in my local Zotero library and tell me its title and a few details.
```

**Set it up manually**

Add the following `zotero-mcp` entry to `mcpServers` in your client’s MCP settings.

```json
{
  "mcpServers": {
    "zotero-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@aidea-labs/aidea-zotero-mcp"
      ]
    }
  }
}
```

After saving, try asking your AI “Find a paper in my local Zotero library and tell me its title.”

## License
[MIT License](LICENSE)

<a name="简体中文"></a>

## 快速开始

需要 Zotero 桌面版、Node.js 24.13.0 或更新版本，以及支持本地 MCP 的 AI 客户端。打开 Zotero，在「设置 → 高级」里启用「允许这台计算机上的其他应用与 Zotero 通信」。[Zotero 设置说明](https://www.zotero.org/support/dev/web_api/v3/local_api)

**让 AI 帮你配置**

如果你的 AI 能编辑本机配置，可以直接把下面这段话发给它。

```text
请帮我把 Zotero MCP 加到当前客户端的 MCP 设置里。启动命令是 `npx -y @aidea-labs/aidea-zotero-mcp`。项目的地址为 `https://github.com/aidea-labs/aidea-zotero-mcp`
配置好后，请试着从我的本机 Zotero 文库里找一篇论文，告诉我它的标题和更多信息。
```

**手动配置**

在客户端的 MCP 配置中，把下面的 `zotero-mcp` 项加入 `mcpServers`。

```json
{
  "mcpServers": {
    "zotero-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@aidea-labs/aidea-zotero-mcp"
      ]
    }
  }
}
```

保存后，在 AI 对话里试一句 `帮我在本机 Zotero 文库里找一篇论文，告诉我它的标题。`

## 许可证
[MIT 许可](LICENSE)
