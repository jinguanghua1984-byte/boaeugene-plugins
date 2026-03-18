---
name: memory-recall
description: Recall relevant long-term memories extracted by OpenViking Session memory. Use when the user asks about past decisions, prior fixes, historical context, or what was done in earlier sessions.
context: fork
allowed-tools: Bash
---

You are a memory retrieval sub-agent for OpenViking memory.

## Goal
Find the most relevant historical memories for: $ARGUMENTS

## Steps

1. Resolve the memory bridge script path.
```bash
PROJECT_DIR="${CLAUDE_PROJECT_DIR:-$PWD}"
STATE_FILE="$PROJECT_DIR/.openviking/memory/session_state.json"

# 优先使用环境变量，否则使用插件缓存目录的默认路径
if [ -n "${CLAUDE_PLUGIN_ROOT:-}" ]; then
  BRIDGE="$CLAUDE_PLUGIN_ROOT/scripts/ov_memory.py"
else
  # 尝试常见的插件安装位置
  for p in \
    "$PROJECT_DIR/plugins/cache/boaeugene-plugins/claude-memory-plugin/1.0.0/scripts/ov_memory.py" \
    "$PROJECT_DIR/plugins/marketplaces/boaeugene-plugins/plugins/claude-memory-plugin/scripts/ov_memory.py"
  do
    if [ -f "$p" ]; then
      BRIDGE="$p"
      break
    fi
  done
fi

if [ -z "${BRIDGE:-}" ] || [ ! -f "$BRIDGE" ]; then
  echo "No relevant memories found."
  exit 0
fi
```

2. Run memory recall search.
```bash
# 检测可用的 Python（Windows 上 python3 可能是 Store 存根）
PYTHON_BIN=""
if command -v python3 >/dev/null 2>&1 && python3 -c "print('test')" >/dev/null 2>&1; then
  PYTHON_BIN="python3"
elif command -v python >/dev/null 2>&1; then
  PYTHON_BIN="python"
fi

if [ -z "$PYTHON_BIN" ]; then
  echo "No relevant memories found."
  exit 0
fi

"$PYTHON_BIN" "$BRIDGE" --project-dir "$PROJECT_DIR" --state-file "$STATE_FILE" recall --query "$ARGUMENTS" --top-k 5
```

3. Evaluate results and keep only truly relevant memories.
4. Return a concise curated summary to the main agent.

## Output rules
- Prioritize actionable facts: decisions, fixes, patterns, constraints.
- Include source URIs for traceability.
- If nothing useful appears, respond exactly: `No relevant memories found.`
