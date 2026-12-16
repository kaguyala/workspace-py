# workspace-py
# LLM / Agent 开发学习与实践总结（ReAct 旅行助手）

## 1. 核心概念速览

### LLM 是什么
LLM（大语言模型）是一个“读过海量文本、特别会接话的超级自动补全器”。它根据上下文预测下一个词，循环生成回答；不是数据库，也不是搜索引擎，可能产生幻觉。

### Agent 与普通 AI 应用的区别
判断关键：**控制流是谁决定的。**

- **固定流程 / 工作流**：步骤由开发者提前写死 → 属于 AI 应用 / Workflow，不一定是严格 Agent。
- **Agent（狭义）**：由 LLM 在运行时动态决定下一步、调用工具、观察结果并继续循环。
- **Agent 开发（广义）**：常作为伞形术语，覆盖工作流编排、工具调用、记忆、多 Agent 协作，以及纯自主 Agent。现实中多数生产系统是混合体。

### AI 应用 vs Agent 开发
- **AI 应用开发**：更大的伞，包括推荐系统、OCR、人脸识别、固定流程 RAG 等。
- **Agent 开发**：AI 应用的一个分支，强调自主决策、工具调用、多步执行循环。
- 例如普通视觉识别：图片进、结果出，控制流固定，一般不是 Agent；只有加入“感知 → 决策 → 操作 → 观察 → 再决策”循环的视觉 Agent 才算。

### 纯模型 vs Agent 系统
| 维度 | 纯模型 API | 完整 Agent 系统 |
|---|---|---|
| 本质 | 无状态、单步决策/生成引擎 | 有状态、闭环运行系统 |
| 记忆 | 默认不持久记住；历史靠应用每轮重传 | 外部会话状态、长期记忆、摘要/压缩 |
| 工具 | 只能输出调用意图 | 框架负责实际执行、权限、回传结果 |
| 容错 | 单次输出，出错难恢复 | 重试、验证、反思、回滚 |
| 分工 | 大脑（理解与决策） | 手脚 + 循环 + 记忆 + 环境 |

**结论：Agent = 模型（决策）+ 宿主/框架（工具、循环、权限、执行）+ 环境。**

### API 与联网搜索
- **API**：软件之间约定好的“对话窗口/插座”，按格式请求并返回结果。
- LLM 的搜索功能不是简单靠 Python 爬虫爬全网。完整链路通常是：
  **查询改写 → 搜索引擎/Tavily 等 API 召回 → 内容清洗 → 模型生成并引用**。
- Python 常作为胶水语言和开发层；生产实现更常调用搜索 API，而非自研爬虫。

---

## 2. 岗位与就业环境判断（2026–2028 窗口）

- **Agent 开发适用面广**：渗透制造、金融、医疗、政务、教育、具身智能等；但存量岗位绝对数仍小于 Java，Java 仍是企业后端基本盘。
- **稀缺是真实的，但属于结构性稀缺**：缺的是能把系统经验迁移到 Agent 工程化、能落地生产的人，不是只会调 API 搭 Demo 的人。
- **高校供给滞后**：系统化 Agent 课程/专业刚起步，首批规模化科班供给预计 2027–2028 后才逐步出现。
- **35+ 从业者**：瓶颈更多是意愿和经验可迁移性，而非纯体力；系统架构、可靠性、故障处理经验在 Agent 工程里有杠杆。
- **Python vs Java**：
  - Python：Agent 核心逻辑、推理编排、RAG、多 Agent 的主流首选。
  - Java：企业级承载、事务一致性、高并发、存量系统集成与工程底座。
  - 现实是双栈分工：Python 做大脑，Java 做躯干，通过 API/消息队列衔接。
- **FDE（Forward Deployed Engineer，前沿部署工程师）**：
  - 驻场/贴近业务，把通用 AI 能力适配进客户真实生产环境，对业务结果负责。
  - 需要工程能力 + AI 工程化 + 业务沟通；多为有经验的工程师/产品/行业背景者自学转型，入门级岗位极少。
  - 适合把既有系统经验直接变现，但伴随出差、模糊需求和交付压力。

---

## 3. 实战项目：ReAct 旅行助手

### 架构与运行流程
```text
用户请求
  → 构造历史 Prompt
  → 调用 LLM（系统提示要求输出 Thought + Action）
  → 解析 Action
      ├─ 调用 get_weather(city)
      ├─ 调用 get_attraction(city, weather)
      └─ Finish[最终答案]
  → 把 Observation 追加进历史
  → 循环直到 Finish 或达到最大轮数
```

### 三个关键组件
1. **系统 Prompt（`AGENT_SYSTEM_PROMPT`）**  
   规定角色、可用工具、输出格式：每次只输出一对 `Thought` / `Action`；Action 必须是工具调用或 `Finish[...]`。
2. **工具函数**
   - `get_weather(city)`：调用 `wttr.in` JSON 接口查实时天气。
   - `get_attraction(city, weather)`：调用 **Tavily Search API** 联网搜索该城市在当前天气下的景点推荐。
3. **OpenAI 兼容客户端（`OpenAICompatibleClient`）**  
   通过 `base_url` + `api_key` + `model` 调用兼容 OpenAI Chat Completions 的服务，返回模型文本。

### Tavily 在这里的作用
- 位于 `get_attraction` 内部，负责外部联网搜索与结果清洗。
- `include_answer=True` 时优先返回综合性 `answer`；否则格式化 `results` 的标题和内容。
- 返回文本作为 `Observation` 喂回 LLM，由 LLM 汇总成最终推荐。
- 没配 Tavily Key 时，景点搜索会失败；也可替换为 Bing/Google/Serper/DuckDuckGo 等搜索 API。

---

## 4. PyCharm 配置与运行

### 4.1 创建项目与虚拟环境
1. PyCharm → New Project → Pure Python。
2. 选择 Project venv，Python 3.9+。
3. 打开 Terminal，确认提示符带 `(.venv)`。

### 4.2 安装依赖
```bash
pip install requests tavily-python openai
# 国内加速可选：
# pip install requests tavily-python openai -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 4.3 配置环境变量
推荐两种方式：

**方式 A：PyCharm 运行配置**
- 右上角运行配置下拉 → Edit Configurations → Python → 新建/选中当前脚本。
- Environment variables 中添加：
  - `API_KEY=<你的平台Key>`
  - `BASE_URL=<平台OpenAI兼容地址，如 https://api.weimeta.cn/v1>`
  - `MODEL_ID=<平台实际模型ID>`
  - `TAVILY_API_KEY=<你的完整 Tavily Key，包含 tvly- 前缀>`
- 保存后重启 PyCharm 或至少重启运行配置。

**方式 B：`.env` 文件（推荐）**
```env
API_KEY=sk-你的新Key
BASE_URL=https://api.weimeta.cn/v1
MODEL_ID=deepseek-v4-1-flash-261017
TAVILY_API_KEY=tvly-你的新TavilyKey
```
代码中使用 `python-dotenv` 加载，且把 `.env` 加入 `.gitignore`。

### 4.4 推荐的安全配置写法
> 不要把真实密钥硬编码或写进 `os.environ.get("sk-...")`。

```python
import os

API_KEY = os.environ.get("API_KEY")
BASE_URL = os.environ.get("BASE_URL", "https://api.weimeta.cn/v1")
MODEL_ID = os.environ.get("MODEL_ID", "deepseek-v4-1-flash-261017")

if not API_KEY:
    raise RuntimeError("未配置 API_KEY 环境变量")

# get_attraction 依赖该环境变量
if not os.environ.get("TAVILY_API_KEY"):
    raise RuntimeError("未配置 TAVILY_API_KEY 环境变量")

llm = OpenAICompatibleClient(
    model=MODEL_ID,
    api_key=API_KEY,
    base_url=BASE_URL,
)
```

---

## 5. 本次排错记录（复盘）

### 问题 1：`'str' object has no attribute 'choices'`
**现象**：调用 LLM 时收到字符串而不是 `ChatCompletion` 对象。  
**常见原因**：
- `BASE_URL` 或 `MODEL_ID` 不匹配；
- 第三方平台返回了错误文本/非标准响应；
- 模型名不存在。

**修复思路**：
- 确认平台地址是否带 `/v1`；
- 用平台模型列表接口确认 `MODEL_ID`；
- 在 `generate` 中先打印/判断 `type(response)`。

### 问题 2：`Missing credentials. Please pass an api_key...`
**现象**：`OpenAI` 客户端初始化时 `api_key` 是 `None`。  
**根因**：写了
```python
API_KEY = os.environ.get("sk-Qtt2z...")
```
括号里应是**环境变量名**，不是 Key 本身。系统里不存在名为 `sk-...` 的环境变量，于是返回 `None`。

**修复**：
```python
API_KEY = os.environ.get("API_KEY")
# 或测试阶段：
# API_KEY = "sk-你的新Key"
```

### 问题 3：`TAVILY_API_KEY` 缺失或前缀丢失
**现象**：后续景点搜索报未配置/鉴权失败。  
**原因**：
- 只定义了 Python 变量但没写入 `os.environ`；
- 写入时丢了 `tvly-` 前缀；
- 把覆盖环境变量的那行注释掉了。

**修复**：
```python
os.environ["TAVILY_API_KEY"] = os.environ.get("TAVILY_API_KEY") or "tvly-你的新Key"
```
或直接统一通过运行配置/.env 注入完整值。

### 问题 4：第三方平台地址与模型 ID
- 平台截图显示为第三方聚合/中转站（如 `api.weimeta.cn`）。
- OpenAI 兼容地址通常需要 `/v1`，即 `https://api.weimeta.cn/v1`。
- 模型 ID 必须以平台“模型广场/模型列表”为准，不能混用官方 DeepSeek 名称。
- 若界面提示“兼容 Claude API”，注意那可能是 Anthropic 协议端点；OpenAI SDK 需用 OpenAI 兼容端点。

### 问题 5：`MODEL_ID` 无效
- DeepSeek 官方通常使用 `deepseek-chat` / `deepseek-reasoner` 等；
- 第三方平台可能使用 `deepseek-v4-1-flash-261017` 这类自定义 ID；
- 最可靠方法：调用 `client.models.list()` 查看可用模型 ID。

---

## 6. 安全提醒

1. 对话中曾出现真实 API Key，应视为**已暴露**：
   - 立即到平台后台作废并重新生成 `API_KEY`；
   - 立即撤销并重新生成 `TAVILY_API_KEY`；
   - 检查调用记录/账单是否有异常。
2. 新 Key 只放 `.env` 或运行配置，不再贴到聊天、截图、代码仓库。
3. `.env` 必须加入 `.gitignore`。
4. 如果曾提交到 Git，换 Key 比清理历史更省事。
5. 聊天记录会被传输和处理，任何真实密钥都不应发到对话中。

---

## 7. 一句话总结

**纯 LLM 是无状态的单步决策引擎；Agent 通过外部循环、工具、记忆和容错机制，把它变成能完成多步任务的系统。本项目的核心就是：用 ReAct Prompt + 两个工具（天气、Tavily 搜索）+ OpenAI 兼容客户端，跑通一个最小可用的旅行助手 Agent；而排错的关键在于密钥读取写法、平台 Base URL / 模型 ID 匹配，以及运行环境变量的正确注入。**
