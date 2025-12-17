# MCP-Agent 智能工具集成框架

## 项目概述
MCP Agent 是一个基于 Multi-Component Protocol (MCP) 和大语言模型的智能工具集成框架，支持通过自然语言交互调用多种外部工具（如天气查询、文件操作、地图服务等）。框架采用模块化设计，可灵活扩展工具类型，适用于快速构建具备工具调用能力的智能应用。

## 核心功能
- 自然语言驱动的工具调用：通过大语言模型（默认采用通义千问）解析用户指令，自动选择合适工具执行
- 多工具协同：支持同时集成天气查询、本地文件操作、高德地图等多种服务
- 双交互模式：提供 CLI 交互式客户端与 HTTP API 服务，满足不同场景需求
- 模块化扩展：通过标准化接口轻松添加新工具服务

## 技术栈
- 核心框架：LangGraph、LangChain（提供 Agent 能力与工具集成）
- 通信协议：MCP (Multi-Component Protocol)
- 大语言模型：通义千问（通过 DashScope API）
- 服务端：FastAPI + Uvicorn（提供 HTTP 接口）
- 环境管理：python-dotenv（配置管理）
- 网络请求：httpx（异步 HTTP 客户端）

## 文件结构说明
```
project/
├── api_server.py        # FastAPI 服务器，提供 HTTP 接口服务
├── client.py            # 交互式 CLI 客户端，支持持续对话
├── client_simple.py     # 单次调用示例，展示函数式集成方式
├── weather_server.py    # 天气查询 MCP 服务端（基于 OpenWeather API）
├── write_server.py      # 文件写入 MCP 服务端（本地文件操作）
├── servers_config.json  # MCP 服务配置清单，定义可用工具服务
├── agent_prompts.txt    # Agent 系统提示词，定义工具调用逻辑与行为规范
├── requirements.txt     # 项目依赖清单
└── .env                 # 环境变量配置（API 密钥等敏感信息）
```

## 环境准备

### 前置条件
- Python 3.10
- 有效的 API 密钥：
  - 通义千问 API 密钥（`DASHSCOPE_API_KEY`）
  - OpenWeather API 密钥（`OPENWEATHER_API_KEY`，可选，用于天气查询）
  - 高德地图 API 密钥（可选，用于地图服务）

### 安装步骤
1. 克隆项目代码库到本地
2. 安装依赖包：
   ```bash
   pip install -r requirements.txt
   ```
3. 配置环境变量：
   - 创建 `.env`（若不存在则创建）
   - 填入必要的 API 密钥：
     ```env
     MODEL=qwen-plus  # 可指定其他通义千问模型
     DASHSCOPE_API_KEY=your_dashscope_api_key
     OPENWEATHER_API_KEY=your_openweather_api_key
     ```

4. 配置工具服务（可选）：
   - 编辑 `servers_config.json`，补充高德地图服务链接（若需使用）：
     ```json
     "amap-maps": {
       "transport": "sse",
       "url": "your_amap_sse_url"
     }
     ```

## 使用指南

### 1. CLI 交互式客户端（推荐用于测试）
启动客户端进行实时对话：
```bash
python client.py
```
- 输入自然语言指令（如"查询上海天气"、"记录今日待办事项"）
- 输入 `quit` 退出对话
- 示例：
  ```
  🤖 MCP Agent 已启动，输入 'quit' 退出

  你: 北京今天的天气怎么样？
  AI: 今天是20XX年XX月XX日，北京的天气情况如下：
  
  - **天气状况**：白天晴，夜间多云
  - **气温**：最高气温6℃，最低气温-4℃
  - **风向风力**：西南风，风力1-3级

  温馨提示：昼夜温差较大，白天较适宜户外活动，但早晚寒冷，请注意保暖。
  
  你: 帮我记录这段话：明天上午9点开会
  AI: 已成功将“明天上午9点开会”记录到文件中。
  
  文件路径：`./output/note_20251217_165712.txt`
  
  如有其他需要记录的内容，欢迎随时告诉我！
  ```

### 2. HTTP API 服务（推荐用于集成）
启动 FastAPI 服务：
```bash
python api_server.py
```
服务默认运行在 `http://0.0.0.0:8000`，提供以下接口：

#### 聊天接口
- 地址：`/chat`
- 方法：`POST`
- 请求体：
  ```json
  {
    "message": "查询深圳的天气",
    "thread_id": "user123"  // 可选，用于会话跟踪
  }
  ```
- 响应示例：
  ```json
  {
    "content": "🌍 Shenzhen, CN\n🌡 温度: 28°C\n💧 湿度: 65%\n🌬 风速: 3.0 m/s\n🌤 天气: 多云",
    "status": "success",
    "error": null
  }
  ```

### 3. 工具服务单独运行（可选）
可单独启动某个工具服务进行调试：
```bash
# 启动天气服务
python weather_server.py

# 启动文件写入服务
python write_server.py
```

## 工具扩展指南
如需添加新工具服务，需完成以下步骤：
1. 创建工具服务文件（如 `xxx_server.py`）
2. 使用 `FastMCP` 初始化服务，并通过 `@mcp.tool()` 装饰器定义工具函数：
   ```python
   from mcp.server.fastmcp import FastMCP
   mcp = FastMCP("XXXServer")

   @mcp.tool()
   async def tool_function(param: str) -> str:
       """工具功能描述"""
       # 实现工具逻辑
       return result
   ```
3. 在 `servers_config.json` 中添加服务配置：
   ```json
   "xxx": {
     "command": "python",
     "args": ["xxx_server.py"],
     "transport": "stdio"
   }
   ```
4. 重启客户端或 API 服务，新工具将自动被 Agent 识别

## 注意事项
- `.env` 文件包含敏感信息，请勿提交至代码仓库
- 工具服务需与客户端在同一网络环境下运行
- 部分工具（如天气查询）依赖外部 API，需确保网络通畅
- 高并发场景下建议使用进程管理工具（如 Supervisor）维护服务

## 故障排除
- **工具调用失败**：检查 `servers_config.json` 配置是否正确，工具服务是否正常运行
- **API 密钥错误**：确认 `.env` 中的密钥有效，可通过更换密钥重试
- **网络问题**：检查网络连接，部分 API 可能需要科学上网
- **依赖冲突**：尝试使用虚拟环境重新安装依赖

