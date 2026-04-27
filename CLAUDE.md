# ONE IN APP - 项目架构文档

## 项目概述

ONE IN APP 是一款基于 Flutter 的跨平台应用，实现"一句话生成软件"功能。通过多 Agent 协作体系，用户只需描述需求，应用自动生成完整的代码项目。

## 技术栈

| 类别 | 技术选型 |
|------|----------|
| 跨平台框架 | Flutter 3.x (Dart) |
| 状态管理 | Riverpod |
| HTTP 客户端 | Dio |
| 安全存储 | flutter_secure_storage |
| 文件分享 | share_plus |
| 压缩打包 | archive |
| 代码高亮 | flutter_highlight |

## 架构设计

```
lib/
├── main.dart                    # 应用入口
├── app.dart                     # MaterialApp 配置
│
├── core/                        # 核心层
│   ├── api/                     # LLM API 通信
│   │   ├── llm_client.dart     # 抽象 API 客户端
│   │   ├── openai_client.dart  # OpenAI 兼容实现
│   │   ├── anthropic_client.dart # Claude API 适配
│   │   └── streaming_handler.dart # 流式响应处理
│   │
│   ├── security/                # 安全模块
│   │   └── secure_storage.dart  # API Key 加密存储
│   │
│   └── constants/               # 常量定义
│       └── agent_prompts.dart   # Agent System Prompts
│
├── domain/                      # 领域层
│   ├── model/                   # 数据模型
│   │   ├── project.dart         # 项目模型
│   │   ├── message.dart          # 消息模型
│   │   ├── agent_state.dart      # Agent 状态
│   │   └── tool_call.dart        # 工具调用模型
│   │
│   └── repository/               # 仓库接口
│       └── project_repository.dart
│
├── application/                 # 应用层
│   ├── agent/                   # Agent 系统
│   │   ├── agent_loop.dart      # Agent 循环引擎
│   │   ├── agent_tool.dart      # 工具抽象基类
│   │   ├── tools/               # 内置工具
│   │   │   ├── write_file_tool.dart
│   │   │   ├── read_file_tool.dart
│   │   │   ├── ask_user_tool.dart
│   │   │   └── list_projects_tool.dart
│   │   └── agents/              # 专业 Agent
│   │       ├── base_agent.dart
│   │       ├── product_manager_agent.dart
│   │       ├── architect_agent.dart
│   │       ├── frontend_agent.dart
│   │       ├── backend_agent.dart
│   │       └── review_agent.dart
│   │
│   ├── orchestrator/            # 编排器
│   │   └── agent_orchestrator.dart # Agent 阶段切换
│   │
│   └── providers/               # Riverpod Providers
│       ├── api_provider.dart
│       ├── project_provider.dart
│       ├── chat_provider.dart
│       └── agent_provider.dart
│
├── infrastructure/              # 基础设施层
│   ├── file_system/             # 文件系统
│   │   └── project_file_service.dart
│   │
│   └── platform/                # 平台通道
│       └── platform_capability.dart
│
└── presentation/               # 展示层
    ├── screens/                 # 页面
    │   ├── home_screen.dart
    │   ├── chat_screen.dart
    │   ├── project_screen.dart
    │   ├── settings_screen.dart
    │   └── code_preview_screen.dart
    │
    ├── widgets/                 # 组件
    │   ├── chat_message.dart
    │   ├── choice_card.dart
    │   ├── code_block.dart
    │   ├── file_tree.dart
    │   ├── stream_text.dart
    │   └── agent_indicator.dart
    │
    └── theme/                   # 主题
        └── app_theme.dart
```

## Agent 体系

### 阶段状态机

```
用户输入需求
     ↓
┌─────────────────────────┐
│   PRODUCT_MANAGER       │ ← 需求分析、澄清问题
│   (产品经理 Agent)        │
└─────────────────────────┘
     ↓ (产出: 需求文档)
┌─────────────────────────┐
│   ARCHITECT             │ ← 技术选型、目录设计
│   (架构师 Agent)          │
└─────────────────────────┘
     ↓ (产出: 技术方案)
┌─────────────────────────┐
│   FRONTEND / BACKEND    │ ← 代码生成（可并行）
│   (前端/后端 Agent)       │
└─────────────────────────┘
     ↓ (产出: 代码文件)
┌─────────────────────────┐
│   REVIEW                │ ← 代码审查
│   (审阅 Agent)           │
└─────────────────────────┘
     ↓
  项目完成 → 导出 ZIP
```

### 工具系统

所有工具实现 `AgentTool` 抽象接口：

```dart
abstract class AgentTool {
  String get name;
  String get description;
  Map<String, dynamic> get parameters; // JSON Schema
  Future<ToolResult> execute(Map<String, dynamic> args);
}
```

**内置工具**:
- `write_file` - 写入代码文件到项目目录
- `read_file` - 读取文件内容
- `ask_user` - 暂停并请求用户选择（触发 UI 事件）
- `list_projects` - 列出已有项目
- `get_project_structure` - 获取项目文件树

## API 通信

### OpenAI 兼容接口

```dart
// 请求格式
POST /v1/chat/completions
{
  "model": "gpt-4",
  "messages": [...],
  "stream": true,
  "tools": [...],
  "tool_choice": "auto"
}

// 工具调用响应
{
  "choices": [{
    "finish_reason": "tool_calls",
    "message": {
      "tool_calls": [{
        "id": "call_xxx",
        "type": "function",
        "function": {
          "name": "write_file",
          "arguments": "{\"path\":\"...\",\"content\":\"...\"}"
        }
      }]
    }
  }]
}
```

### Anthropic Claude 适配

```dart
// 使用 Claude Messages API + tool_use
POST /v1/messages
{
  "model": "claude-3-5-sonnet",
  "messages": [...],
  "tools": [...]
}
```

## 安全设计

- **API Key 存储**: flutter_secure_storage
  - iOS: Keychain
  - Android: EncryptedSharedPreferences
  - Windows/macOS: 加密本地文件
- **传输安全**: HTTPS only
- **本地存储**: 项目文件隔离在应用沙盒内

## 平台能力差异

| 功能 | Windows/macOS | iOS/Android |
|------|--------------|-------------|
| 代码生成 | ✅ | ✅ |
| 文件写入 | ✅ | ✅ |
| ZIP 导出 | ✅ | ✅ |
| 执行命令 | ✅ | ❌ |
| VS Code 打开 | ✅ | ❌ |
| AirDrop/云盘 | ❌ | ✅ |

## 交互流程

```
1. 用户输入: "帮我做一个记账应用"
          ↓
2. PM Agent 分析 → ask_user: "请选择UI风格"
   ┌─────────┬─────────┬─────────┐
   │ 简约风格 │ 卡片风格 │ 科技风格 │
   └─────────┴─────────┴─────────┘
          ↓ 用户选择 "简约风格"
3. PM Agent 继续 → ask_user: "需要哪些功能"
   ┌─────────┬─────────┬─────────┐
   │ 支出记录 │ 预算提醒 │ 统计图表 │
   └─────────┴─────────┴─────────┘
          ↓ 用户选择
4. Architect Agent 设计架构
5. Frontend/Backend Agent 生成代码
6. Review Agent 审查代码
7. 项目完成 → 展示文件树 → 导出
```

## 状态管理 (Riverpod)

```dart
// 核心 Providers
final apiClientProvider = Provider<LLMClient>((ref) => ...);
final currentProjectProvider = StateNotifierProvider<ProjectNotifier, Project?>((ref) => ...);
final chatMessagesProvider = StateNotifierProvider<ChatNotifier, List<Message>>((ref) => ...);
final agentStateProvider = StateProvider<AgentPhase>((ref) => AgentPhase.idle);
final platformCapabilityProvider = Provider<PlatformCapability>((ref) => ...);
```

## 文件结构约定

每个生成的项目目录:

```
projects/
└── {project_id}/
    ├── SPEC.md              # 需求规格文档
    ├── README.md            # 项目说明
    ├── src/                 # 源代码
    │   ├── main.dart
    │   └── ...
    └── assets/              # 资源文件
```

## 代码规范

- Dart 格式化: `dart format`
- 类型检查: `dart analyze`
- 命名: 遵循 Dart 惯例（camelCase 类名，snake_case 文件名）
