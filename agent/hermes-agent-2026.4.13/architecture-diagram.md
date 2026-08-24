# Hermes Agent 2026.4.13 详细架构图

```mermaid
flowchart TD
    subgraph 用户交互层
        A[CLI命令行接口] -->|启动| B[hermes_cli模块]
        C[消息平台] -->|消息| D[Gateway网关]
        C1[Telegram] --> C
        C2[Discord] --> C
        C3[Slack] --> C
        C4[WhatsApp] --> C
        C5[Signal] --> C
        C6[Email] --> C
        C7[Home Assistant] --> C
        C8[Webhook] --> C
    end

    subgraph 核心引擎层
        B -->|创建| E[AIAgent核心]
        D -->|创建| E
        E -->|工具调用| F[工具系统]
        E -->|记忆管理| G[内存系统]
        E -->|模型调用| H[模型提供商]
        E -->|会话管理| I[会话系统]
        E -->|技能管理| J[技能系统]
        E -->|上下文管理| K[上下文系统]
    end

    subgraph 工具系统
        F --> F1[terminal_tool]
        F1 --> F11[本地终端]
        F1 --> F12[Docker容器]
        F1 --> F13[SSH远程]
        F1 --> F14[Modal]
        F1 --> F15[Daytona]
        F1 --> F16[Singularity]
        F --> F2[browser_tool]
        F2 --> F21[Chrome浏览器]
        F2 --> F22[会话录制]
        F --> F3[file_tool]
        F3 --> F31[文件读写]
        F3 --> F32[文件搜索]
        F3 --> F33[代码分析]
        F --> F4[web_tool]
        F4 --> F41[网页搜索]
        F4 --> F42[内容提取]
        F --> F5[skills_tool]
        F5 --> F51[技能管理]
        F5 --> F52[技能执行]
        F --> F6[memory_tool]
        F6 --> F61[记忆读写]
        F6 --> F62[用户档案]
        F --> F7[process_registry]
        F7 --> F71[进程管理]
        F7 --> F72[后台任务]
        F --> F8[tirith_security]
        F8 --> F81[安全扫描]
        F8 --> F82[漏洞检测]
        F --> F9[mcp_tool]
        F9 --> F91[MCP服务器]
        F9 --> F92[外部工具]
    end

    subgraph 内存系统
        G --> G1[memory_manager]
        G1 --> G11[记忆提取]
        G1 --> G12[记忆存储]
        G --> G2[memory_provider]
        G2 --> G21[本地存储]
        G2 --> G22[插件存储]
        G --> G3[context_compressor]
        G3 --> G31[上下文压缩]
        G3 --> G32[摘要生成]
        G --> G4[honcho集成]
        G4 --> G41[用户建模]
        G4 --> G42[对话分析]
    end

    subgraph 模型提供商
        H --> H1[OpenRouter]
        H1 --> H11[200+模型]
        H --> H2[Anthropic]
        H2 --> H21[Claude系列]
        H --> H3[OpenAI]
        H3 --> H31[GPT系列]
        H --> H4[Kimi/Moonshot]
        H4 --> H41[Moonshot系列]
        H --> H5[Nous Portal]
        H5 --> H51[Nous模型]
        H --> H6[自定义端点]
        H6 --> H61[本地模型]
        H6 --> H62[私有部署]
    end

    subgraph 会话系统
        I --> I1[SessionStore]
        I1 --> I11[会话存储]
        I1 --> I12[会话恢复]
        I --> I2[SessionDB]
        I2 --> I21[SQLite存储]
        I2 --> I22[会话搜索]
        I --> I3[轨迹管理]
        I3 --> I31[轨迹生成]
        I3 --> I32[轨迹压缩]
    end

    subgraph 技能系统
        J --> J1[skill_utils]
        J1 --> J11[技能发现]
        J1 --> J12[技能执行]
        J --> J2[Skills Hub]
        J2 --> J21[技能库]
        J2 --> J22[技能安装]
        J --> J3[skill_commands]
        J3 --> J31[技能命令]
        J3 --> J32[技能创建]
    end

    subgraph 上下文系统
        K --> K1[context_engine]
        K1 --> K11[上下文构建]
        K1 --> K12[上下文检索]
        K --> K2[context_references]
        K2 --> K21[引用管理]
        K2 --> K22[相关内容]
        K --> K3[subdirectory_hints]
        K3 --> K31[目录提示]
        K3 --> K32[路径分析]
    end

    subgraph 平台适配器
        D -->|管理| J1[TelegramAdapter]
        J1 --> J11[消息处理]
        J1 --> J12[文件上传]
        D -->|管理| J2[DiscordAdapter]
        J2 --> J21[消息处理]
        J2 --> J22[语音转文字]
        D -->|管理| J3[SlackAdapter]
        J3 --> J31[消息处理]
        J3 --> J32[文件共享]
        D -->|管理| J4[WhatsAppAdapter]
        J4 --> J41[消息处理]
        J4 --> J42[桥接集成]
        D -->|管理| J5[SignalAdapter]
        J5 --> J51[消息处理]
        J5 --> J52[加密通信]
        D -->|管理| J6[EmailAdapter]
        J6 --> J61[邮件处理]
        J6 --> J62[附件处理]
        D -->|管理| J7[HomeAssistantAdapter]
        J7 --> J71[设备控制]
        J7 --> J72[状态查询]
        D -->|管理| J8[WebhookAdapter]
        J8 --> J81[HTTP回调]
        J8 --> J82[事件处理]
    end

    subgraph 辅助系统
        E -->|使用| L1[error_classifier]
        L1 --> L11[错误分类]
        L1 --> L12[错误处理]
        E -->|使用| L2[usage_pricing]
        L2 --> L21[成本估算]
        L2 --> L22[使用统计]
        E -->|使用| L3[retry_utils]
        L3 --> L31[重试机制]
        L3 --> L32[退避策略]
        E -->|使用| L4[display]
        L4 --> L41[终端显示]
        L4 --> L42[消息格式化]
        E -->|使用| L5[title_generator]
        L5 --> L51[会话标题]
        L5 --> L52[内容摘要]
    end

    subgraph 配置系统
        B -->|加载| M1[config.yaml]
        D -->|加载| M1
        M1 --> M11[模型配置]
        M1 --> M12[终端配置]
        M1 --> M13[浏览器配置]
        M1 --> M14[安全配置]
        M1 --> M15[平台配置]
        M1 -->|环境变量| M2[.env文件]
        M2 --> M21[API密钥]
        M2 --> M22[环境设置]
    end

    subgraph 安全系统
        E -->|使用| N1[redact]
        N1 --> N11[敏感信息脱敏]
        N1 --> N12[密钥保护]
        E -->|使用| N2[approval系统]
        N2 --> N21[命令审批]
        N2 --> N22[权限控制]
        E -->|使用| N3[沙箱隔离]
        N3 --> N31[容器隔离]
        N3 --> N32[权限限制]
        E -->|使用| N4[pairing]
        N4 --> N41[用户配对]
        N4 --> N42[访问控制]
    end

    subgraph 部署选项
        O1[本地部署] --> E
        O2[Docker容器] --> E
        O21[Dockerfile] --> O2
        O22[Docker Compose] --> O2
        O3[SSH远程] --> E
        O4[Daytona] --> E
        O41[Serverless] --> O4
        O5[Singularity] --> E
        O6[Modal] --> E
        O61[Serverless] --> O6
    end

    subgraph 定时任务系统
        P1[cron调度器] -->|执行| P2[定时任务]
        P2 -->|消息| D
        P2 -->|执行| E
        P1 --> P11[任务管理]
        P1 --> P12[调度配置]
    end

    %% 详细交互
    A -->|hermes命令| B
    B -->|创建AIAgent| E
    D -->|消息事件| E
    E -->|执行工具| F
    F -->|工具结果| E
    E -->|调用模型| H
    H -->|模型响应| E
    E -->|存储记忆| G
    E -->|管理会话| I
    E -->|压缩上下文| G3
    E -->|生成轨迹| I3
    E -->|管理技能| J
    E -->|构建上下文| K
    D -->|消息分发| C
    B -->|显示结果| A
    E -->|错误处理| L1
    E -->|成本估算| L2
    E -->|重试机制| L3
    E -->|显示管理| L4
    E -->|标题生成| L5
    E -->|安全处理| N1
    E -->|命令审批| N2
    E -->|沙箱执行| N3
    E -->|用户配对| N4
    P1 -->|触发| P2
    P2 -->|执行| E
    P2 -->|发送| D
```

## 架构组件详细说明

### 1. 用户交互层
- **CLI命令行接口**：通过`hermes`命令启动，提供交互式终端体验，支持多行编辑、命令自动完成、会话历史等功能
- **消息平台**：支持多种消息平台，包括Telegram、Discord、Slack、WhatsApp、Signal、Email、Home Assistant和Webhook

### 2. 核心引擎层
- **AIAgent核心**：主要实现在`run_agent.py`中，负责管理对话流程、工具执行、模型调用和响应处理
- **工具系统**：提供各种工具能力，如终端操作、浏览器控制、文件操作、网页搜索等
- **内存系统**：管理持久化记忆、上下文压缩和用户模型
- **模型提供商**：支持多种LLM提供商，如OpenRouter、Anthropic、OpenAI、Kimi/Moonshot、Nous Portal和自定义端点
- **会话系统**：管理会话状态、轨迹和历史记录
- **技能系统**：管理和执行技能，支持从经验中创建和改进技能
- **上下文系统**：管理和构建对话上下文，提供相关信息和引用

### 3. 工具系统
- **terminal_tool**：提供终端操作能力，支持本地终端、Docker容器、SSH远程、Modal、Daytona和Singularity
- **browser_tool**：提供浏览器控制能力，支持Chrome浏览器和会话录制
- **file_tool**：提供文件操作能力，支持文件读写、文件搜索和代码分析
- **web_tool**：提供网页操作能力，支持网页搜索和内容提取
- **skills_tool**：提供技能管理能力，支持技能管理和执行
- **memory_tool**：提供记忆操作能力，支持记忆读写和用户档案管理
- **process_registry**：提供进程管理能力，支持进程管理和后台任务
- **tirith_security**：提供安全扫描能力，支持安全扫描和漏洞检测
- **mcp_tool**：提供MCP集成能力，支持MCP服务器和外部工具

### 4. 内存系统
- **memory_manager**：管理记忆的提取和存储
- **memory_provider**：提供记忆存储能力，支持本地存储和插件存储
- **context_compressor**：提供上下文压缩能力，支持上下文压缩和摘要生成
- **honcho集成**：提供用户建模能力，支持用户建模和对话分析

### 5. 模型提供商
- **OpenRouter**：提供200+模型的访问
- **Anthropic**：提供Claude系列模型
- **OpenAI**：提供GPT系列模型
- **Kimi/Moonshot**：提供Moonshot系列模型
- **Nous Portal**：提供Nous模型
- **自定义端点**：支持本地模型和私有部署

### 6. 会话系统
- **SessionStore**：管理会话的存储和恢复
- **SessionDB**：提供SQLite存储和会话搜索能力
- **轨迹管理**：管理轨迹的生成和压缩

### 7. 技能系统
- **skill_utils**：提供技能发现和执行能力
- **Skills Hub**：提供技能库和技能安装能力
- **skill_commands**：提供技能命令和技能创建能力

### 8. 上下文系统
- **context_engine**：提供上下文构建和检索能力
- **context_references**：提供引用管理和相关内容能力
- **subdirectory_hints**：提供目录提示和路径分析能力

### 9. 平台适配器
- **TelegramAdapter**：处理Telegram消息和文件上传
- **DiscordAdapter**：处理Discord消息和语音转文字
- **SlackAdapter**：处理Slack消息和文件共享
- **WhatsAppAdapter**：处理WhatsApp消息和桥接集成
- **SignalAdapter**：处理Signal消息和加密通信
- **EmailAdapter**：处理邮件和附件
- **HomeAssistantAdapter**：处理设备控制和状态查询
- **WebhookAdapter**：处理HTTP回调和事件处理

### 10. 辅助系统
- **error_classifier**：提供错误分类和处理能力
- **usage_pricing**：提供成本估算和使用统计能力
- **retry_utils**：提供重试机制和退避策略
- **display**：提供终端显示和消息格式化能力
- **title_generator**：提供会话标题和内容摘要能力

### 11. 配置系统
- **config.yaml**：管理模型配置、终端配置、浏览器配置、安全配置和平台配置
- **.env文件**：管理API密钥和环境设置

### 12. 安全系统
- **redact**：提供敏感信息脱敏和密钥保护能力
- **approval系统**：提供命令审批和权限控制能力
- **沙箱隔离**：提供容器隔离和权限限制能力
- **pairing**：提供用户配对和访问控制能力

### 13. 部署选项
- **本地部署**：在本地环境运行
- **Docker容器**：使用Dockerfile和Docker Compose运行
- **SSH远程**：在远程服务器上运行
- **Daytona**：使用Serverless方式运行
- **Singularity**：在Singularity容器中运行
- **Modal**：使用Serverless方式运行

### 14. 定时任务系统
- **cron调度器**：管理任务和调度配置
- **定时任务**：执行定时任务并发送消息

## 主要流程详细说明

### 1. 启动流程
- **CLI启动**：用户通过`hermes`命令启动，加载配置，初始化AIAgent
- **Gateway启动**：用户通过`hermes gateway start`启动，加载配置，初始化GatewayRunner，连接各平台适配器

### 2. 会话管理
- **会话创建**：为每个用户创建独立会话，生成会话ID
- **会话存储**：将会话状态存储到SessionStore和SessionDB
- **会话恢复**：从存储中恢复会话状态
- **会话搜索**：通过SessionDB搜索历史会话

### 3. 模型调用
- **模型选择**：根据配置选择合适的模型
- **请求构建**：构建模型请求，包括系统提示、用户消息和工具定义
- **API调用**：调用模型API，处理响应
- **响应解析**：解析模型响应，提取工具调用或文本回复

### 4. 工具执行
- **工具选择**：根据模型指令选择合适的工具
- **参数解析**：解析工具参数
- **工具执行**：执行工具，处理结果
- **结果返回**：将工具结果返回给模型

### 5. 记忆管理
- **记忆提取**：从内存系统中提取相关记忆
- **记忆存储**：将重要信息存储到内存系统
- **上下文压缩**：当上下文接近模型限制时，压缩上下文
- **摘要生成**：生成对话摘要，用于压缩上下文

### 6. 技能创建和管理
- **技能发现**：从对话中发现可重用的工作流
- **技能创建**：将工作流创建为技能
- **技能执行**：执行已创建的技能
- **技能改进**：根据使用情况改进技能

### 7. 消息处理
- **消息接收**：从CLI或消息平台接收消息
- **消息路由**：将消息路由到相应的会话
- **消息处理**：处理消息，包括文本、文件和语音
- **消息发送**：将结果发送回用户

### 8. 错误处理
- **错误分类**：分类错误类型
- **错误处理**：根据错误类型采取相应的处理措施
- **重试机制**：对可重试的错误进行重试
- **错误报告**：向用户报告错误

### 9. 安全处理
- **敏感信息脱敏**：对敏感信息进行脱敏处理
- **命令审批**：对危险命令进行审批
- **沙箱隔离**：在沙箱中执行危险操作
- **用户配对**：对消息平台用户进行配对验证

### 10. 定时任务
- **任务调度**：根据配置调度定时任务
- **任务执行**：执行定时任务
- **结果发送**：将任务结果发送到指定平台

## 核心文件详细说明

### 1. 核心引擎文件
- **run_agent.py**：AIAgent核心实现，管理对话流程、工具执行和模型调用
- **agent/anthropic_adapter.py**：Anthropic模型适配器
- **agent/auxiliary_client.py**：辅助客户端，用于处理辅助任务
- **agent/context_compressor.py**：上下文压缩器，用于压缩对话上下文
- **agent/context_engine.py**：上下文引擎，用于构建和管理上下文
- **agent/memory_manager.py**：内存管理器，用于管理记忆
- **agent/prompt_builder.py**：提示构建器，用于构建模型提示

### 2. CLI文件
- **cli.py**：命令行接口实现，处理CLI命令和交互
- **hermes_cli/main.py**：CLI主入口，处理命令解析和执行
- **hermes_cli/commands.py**：命令定义和处理
- **hermes_cli/config.py**：配置管理
- **hermes_cli/models.py**：模型管理

### 3. Gateway文件
- **gateway/run.py**：Gateway主入口，管理平台适配器和消息处理
- **gateway/config.py**：Gateway配置管理
- **gateway/session.py**：会话管理
- **gateway/delivery.py**：消息分发
- **gateway/platforms/**：各平台适配器实现

### 4. 工具文件
- **model_tools.py**：工具定义和管理
- **tools/terminal_tool.py**：终端工具实现
- **tools/browser_tool.py**：浏览器工具实现
- **tools/file_tool.py**：文件工具实现
- **tools/web_tool.py**：网页工具实现
- **tools/skills_tool.py**：技能工具实现
- **tools/memory_tool.py**：记忆工具实现

### 5. 配置文件
- **config.yaml**：主配置文件，管理各种设置
- **.env**：环境变量文件，管理API密钥和环境设置
- **cli-config.yaml.example**：CLI配置示例

### 6. 插件文件
- **plugins/**：各种插件实现，如内存插件、上下文引擎插件等

### 7. 技能文件
- **skills/**：内置技能
- **optional-skills/**：可选技能

### 8. 辅助文件
- **hermes_constants.py**：常量定义
- **hermes_logging.py**：日志管理
- **hermes_state.py**：状态管理
- **utils.py**：通用工具函数

## 技术特点

### 1. 多模型支持
- 支持200+模型，通过OpenRouter、Anthropic、OpenAI等提供商
- 支持模型切换，无需代码更改
- 支持智能模型路由，根据任务选择合适的模型

### 2. 多平台支持
- 支持多种消息平台，包括Telegram、Discord、Slack、WhatsApp、Signal、Email等
- 支持跨平台会话连续性
- 支持语音消息转录

### 3. 学习循环
- 从经验中创建技能
- 技能在使用中自我改进
- 自动提取和存储重要信息到记忆
- 搜索历史会话，提供跨会话回忆

### 4. 并行执行
- 支持并行工具执行，提高效率
- 支持子代理，用于并行工作流

### 5. 安全措施
- 敏感信息脱敏
- 危险命令审批
- 沙箱隔离
- 用户配对验证

### 6. 部署灵活性
- 支持多种部署方式，从本地部署到容器化和云服务
- 支持Serverless部署，降低成本
- 支持持久化环境，保持会话状态

### 7. 研究支持
- 批量轨迹生成
- 轨迹压缩，用于训练下一代工具调用模型
- RL环境集成

## 性能优化

### 1. 缓存机制
- 模型提示缓存，减少输入成本
- 工具结果缓存，避免重复执行
- 会话状态缓存，提高响应速度

### 2. 并行处理
- 并行工具执行，提高效率
- 异步处理，避免阻塞
- 后台任务，不影响主流程

### 3. 资源管理
- 自动清理终端环境和浏览器会话
- 内存使用优化
- 网络请求优化

### 4. 错误处理
- 智能错误分类和处理
- 重试机制，提高可靠性
- 错误报告，便于调试

## 扩展能力

### 1. 插件系统
- 支持内存插件
- 支持上下文引擎插件
- 支持自定义工具

### 2. 技能系统
- 支持创建自定义技能
- 支持技能库
- 支持技能分享

### 3. MCP集成
- 支持连接MCP服务器
- 支持外部工具
- 支持扩展能力

### 4. 定时任务
- 支持定时执行任务
- 支持任务结果发送到指定平台
- 支持复杂任务调度

