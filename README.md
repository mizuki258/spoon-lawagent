# 🧠⚖️ SpoonOS 法律公正助手（Legal Justice Agent）

> 基于 **SpoonOS Agent Framework + LLM + 区块链存证**
> 的可执行法律智能体系统\
> 支持 **法律检索、智能问答、区块链确权与证据存证**

------------------------------------------------------------------------

## ✨ 项目简介

**SpoonOS 法律公正助手** 是一个以 **Agent 为核心** 的 AI
法律应用系统，融合了：

-   🤖 **LLM Agent（ReAct）**：可解释、多步骤推理\
-   📚 **法律条文检索**：基于工具调用的事实增强（RAG-like）\
-   🔗 **区块链存证**：对证据或结论进行上链确权\
-   🧩 **SpoonOS Framework**：Agent + Tool 的可组合执行系统

该系统并非简单的"AI 聊天 Demo"，而是一个**具备真实执行能力的 Agent OS
后端原型**。

------------------------------------------------------------------------

## 🏗️ 系统架构概览

    前端 UI
       │
       ▼
    Flask API
       ├─ /api/chat (ReAct Agent)
       │    ├─ search_laws
       │    └─ notarize_on_chain
       └─ /api/upload-evidence
            └─ EvidenceStorageTool
                 ▼
              区块链存证

------------------------------------------------------------------------

## 🔑 核心功能

### 1️⃣ 法律智能问答

-   自动检索法律条文
-   基于 ReAct 推理给出结论

### 2️⃣ 区块链确权 / 存证

-   文本与文件证据上链
-   生成内容指纹、交易哈希与时间戳

### 3️⃣ Agent + Tool 架构

-   决策与执行解耦
-   可扩展、可组合

------------------------------------------------------------------------

## 📦 项目结构

    .
    ├── app.py
    ├── skills/
    │   ├── legal_skill.py
    │   └── notary_skill.py
    ├── examples/
    │   ├── user_evidence_upload_agent.py
    │   └── auto_evidence_agent.py
    ├── .env
    ├── requirements.txt
    └── README.md

------------------------------------------------------------------------

## ⚙️ 环境配置

### Python

    Python >= 3.9

### 安装依赖

    pip install -r requirements.txt

### .env 示例

    OPENAI_API_KEY=sk-xxxx
    OPENAI_BASE_URL=https://api.deepseek.com
    MODEL_NAME=deepseek-chat
    PRIVATE_KEY=0x....

------------------------------------------------------------------------

## 🚀 启动

    python app.py

------------------------------------------------------------------------

## 🔌 API 示例

### 法律问答

POST /api/chat

``` json
{ "message": "公司拖欠工资怎么办？" }
```

### 证据存证

POST /api/upload-evidence\
FormData: evidence_file

------------------------------------------------------------------------

## 🛣️ Roadmap

-   多角色 Agent
-   结构化存证证书
-   多链支持

------------------------------------------------------------------------

## 📜 License

MIT
