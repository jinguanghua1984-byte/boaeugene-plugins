# BoaEugene Plugins

Claude Code 插件市场，包含个人定制的工作流增强工具。

## 插件列表

<!-- 在添加插件后更新此列表 -->

## 安装

### 注册市场

在 `~/.claude/settings.json` 中添加：

```json
{
  "extraKnownMarketplaces": {
    "boaeugene-plugins": {
      "source": {
        "source": "git",
        "url": "https://github.com/YOUR_USERNAME/boaeugene-plugins.git"
      }
    }
  }
}
```

### 安装插件

```bash
claude /install-plugin boaeugene-plugins:plugin-name
```

## 开发

### 创建新插件

```bash
# 创建插件目录
mkdir -p plugins/your-plugin/.claude-plugin
mkdir -p plugins/your-plugin/commands
mkdir -p plugins/your-plugin/agents
mkdir -p plugins/your-plugin/skills

# 创建插件清单
echo '{"name": "your-plugin"}' > plugins/your-plugin/.claude-plugin/plugin.json
```

### 更新市场

在 `.claude-plugin/marketplace.json` 的 `plugins` 数组中添加新插件：

```json
{
  "plugins": [
    {
      "name": "your-plugin",
      "source": "./plugins/your-plugin",
      "description": "插件描述",
      "version": "1.0.0"
    }
  ]
}
```

## 目录结构

```
boaeugene-plugins/
├── .claude-plugin/
│   └── marketplace.json     # 市场定义
├── plugins/                  # 插件目录
│   └── example-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── commands/         # 斜杠命令
│       ├── agents/           # 代理
│       ├── skills/           # 技能
│       └── hooks/            # 钩子
└── README.md
```

## License

MIT
