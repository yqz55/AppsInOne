# ONE IN APP - TODO List

## 阶段一：项目初始化与核心架构

### 1.1 Flutter 项目搭建
- [ ] 创建 Flutter 项目 `one_in_app`
- [ ] 配置 pubspec.yaml 依赖（flutter_bloc, dio, path_provider, flutter_secure_storage, share_plus, archive）
- [ ] 设置 iOS/Android/Windows/macOS 多平台支持
- [ ] 配置 Android minSdkVersion >= 21
- [ ] 配置 iOS Deployment Target >= 12.0

### 1.2 核心状态管理架构
- [ ] 定义项目状态模型（ProjectState）
- [ ] 创建 Riverpod providers（项目列表、当前项目、会话消息）
- [ ] 实现 Agent 状态机状态定义
- [ ] 配置多端构建验证（flutter build apk/ios/windows/macos）

### 1.3 LLM API 通信层
- [ ] 实现 OpenAI 兼容 API 客户端（dio）
- [ ] 实现 Anthropic Claude API 适配器
- [ ] 实现流式响应处理（Stream API）
- [ ] 实现 Function Calling / Tool Use 解析
- [ ] 创建 API Key 安全存储服务

## 阶段二：Agent 系统

### 2.1 抽象 Agent 框架
- [ ] 定义 AgentTool 抽象类（name, description, parameters, execute）
- [ ] 创建 AgentLoop 核心类
- [ ] 实现 Agent 消息上下文管理
- [ ] 实现 Agent 阶段切换编排器

### 2.2 内置工具实现
- [ ] WriteFileTool - 写入代码文件
- [ ] ReadFileTool - 读取文件内容
- [ ] AskUserTool - 用户选择提问（抛出 UI 事件）
- [ ] ListProjectsTool - 列出项目
- [ ] GetProjectStructureTool - 获取项目结构

### 2.3 专业 Agent 实现
- [ ] ProductManagerAgent - 需求分析、澄清问题
- [ ] ArchitectAgent - 技术选型、目录设计
- [ ] FrontendAgent - 前端代码生成
- [ ] BackendAgent - 后端代码生成
- [ ] ReviewAgent - 代码审查

### 2.4 多 Agent 编排
- [ ] 实现 Agent 阶段状态机（需求分析→架构设计→编码→测试）
- [ ] 实现 Agent 间产物传递机制
- [ ] 实现 Agent 并行/串行执行策略

## 阶段三：用户界面

### 3.1 核心聊天界面
- [ ] 聊天消息列表（支持文本/代码块/选择卡片渲染）
- [ ] 流式文本响应显示
- [ ] 代码块语法高亮（flutter_highlight）
- [ ] 用户消息输入框

### 3.2 选择卡片组件
- [ ] 选项卡片渲染（标题+描述+图标）
- [ ] 多选/单选模式支持
- [ ] 选中动效反馈

### 3.3 项目管理界面
- [ ] 项目列表视图
- [ ] 新建项目入口
- [ ] 项目详情/代码预览
- [ ] 项目结构树（文件树）

### 3.4 设置页面
- [ ] API Key 输入与安全存储
- [ ] API Endpoint 配置
- [ ] 模型选择（GPT-4/Claude/兼容模型）
- [ ] 主题切换（深色/浅色）

### 3.5 响应式布局
- [ ] 手机端单列布局
- [ ] 平板端侧边文件树
- [ ] 桌面端多栏布局

## 阶段四：文件与导出

### 4.1 文件系统
- [ ] 项目目录创建（path_provider）
- [ ] 多级目录结构生成
- [ ] 文件写入/读取/删除
- [ ] 项目删除（清理沙盒）

### 4.2 导出功能
- [ ] 项目打包为 ZIP（archive）
- [ ] 跨平台分享（share_plus）
- [ ] Windows/macOS: "在 VS Code 打开"功能
- [ ] iOS/Android: AirDrop/云盘分享

## 阶段五：平台适配

### 5.1 平台能力检测
- [ ] 实现平台通道检测命令执行能力
- [ ] 桌面端：启用完整功能
- [ ] 移动端：禁用命令执行，仅代码生成

### 5.2 各端特殊处理
- [ ] Windows: 路径处理、VS Code 集成
- [ ] macOS: 路径处理、终端集成
- [ ] iOS: Keychain 存储、安全沙盒
- [ ] Android: EncryptedSharedPreferences、存储权限

## 阶段六：高级功能

### 6.1 对话上下文管理
- [ ] 历史消息持久化
- [ ] 上下文窗口管理（截断策略）
- [ ] 项目间上下文隔离

### 6.2 错误处理与重试
- [ ] API 调用错误重试机制
- [ ] 文件操作错误处理
- [ ] Agent 循环异常恢复

### 6.3 进度反馈
- [ ] Agent 阶段进度指示
- [ ] 文件生成进度
- [ ] 流式输出缓冲

## 阶段七：测试与优化

### 7.1 单元测试
- [ ] Agent 逻辑测试
- [ ] API 客户端测试
- [ ] 文件操作测试

### 7.2 集成测试
- [ ] 完整 Agent 循环测试
- [ ] UI 交互测试

### 7.3 性能优化
- [ ] 流式渲染优化
- [ ] 大文件处理优化
- [ ] 内存占用优化

## 阶段八：发布准备

### 8.1 构建配置
- [ ] iOS App Store 配置
- [ ] Android Play Store 配置
- [ ] Windows/macOS 构建签名

### 8.2 应用商店材料
- [ ] 应用图标设计
- [ ] 应用截图
- [ ] 应用描述文案
