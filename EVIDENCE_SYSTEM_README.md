# 区块链证据上链系统

一个完整的区块链证据上链系统，支持用户通过前端界面连接 Sepolia 钱包并上传证据，后端自动将证据上链存储。

## 功能特性

- 🔗 **钱包连接**: 支持 MetaMask 等 Web3 钱包连接 Sepolia 测试网
- 📄 **证据上传**: 支持多种文件格式（文档、图片、视频、音频、文本）
- ⛓️ **区块链上链**: 使用 Turnkey 安全地将证据哈希和元数据存储到区块链
- 🔍 **交易追踪**: 提供 Etherscan 链接查看上链交易
- 📱 **响应式设计**: 现代化的 Web 界面

## 系统架构

```
前端 (HTML + Web3.js) ←→ Flask API ←→ ToolCallAgent ←→ UserEvidenceUploadTool ←→ Turnkey API ←→ Sepolia 区块链
```

## 核心组件

- **前端**: 现代 Web 界面，支持钱包连接和文件上传
- **Flask API**: RESTful API 服务，处理 HTTP 请求
- **ToolCallAgent**: spoon_ai 的智能代理，协调工具调用
- **UserEvidenceUploadTool**: 自定义工具，处理证据上传和上链逻辑
- **Turnkey**: 区块链钱包服务，提供安全签名和交易广播
- **Sepolia**: 以太坊测试网络，用于验证上链功能

## 快速开始

### 1. 环境准备

```bash
# 克隆项目
cd spoon-core

# 安装后端依赖
pip install -r backend/requirements.txt

# 或者安装所有依赖
pip install -e .
```

### 2. 配置环境变量

复制并编辑环境配置文件：

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置 Turnkey 和 Sepolia：

```dotenv
# Turnkey 配置
TURNKEY_BASE_URL=https://api.turnkey.com
TURNKEY_API_PUBLIC_KEY=your_turnkey_public_key
TURNKEY_API_PRIVATE_KEY=your_turnkey_private_key
TURNKEY_ORG_ID=your_turnkey_org_id
TURNKEY_SIGN_WITH=your_wallet_address

# Sepolia RPC 配置
WEB3_RPC_URL=https://rpc.sepolia.org
# 或者使用 Infura: https://sepolia.infura.io/v3/YOUR_INFURA_KEY
```

### 3. 启动系统

#### 方式一：使用启动脚本
```bash
python start_system.py
```

#### 方式二：手动启动

**终端 1 - 启动后端：**
```bash
cd backend
python app.py
```
后端将在 http://localhost:5000 启动

**终端 2 - 启动前端：**
```bash
cd frontend
python -m http.server 8000
```
前端将在 http://localhost:8000 启动

### 4. 测试系统

运行测试脚本验证系统功能：

```bash
python test_system.py
```

测试包括：
- 健康检查
- Agent 初始化
- 文件上传功能

### 5. 使用系统

1. 打开浏览器访问 http://localhost:8000
2. 点击"连接 MetaMask"按钮，连接您的 Sepolia 钱包
3. 选择要上传的证据文件
4. 填写证据信息（类型、来源、描述）
5. 点击"上传并上链"按钮
6. 等待 Agent 处理完成，查看上链结果和交易链接

## API 接口

### POST /api/upload-evidence
上传证据并上链

**请求参数：**
- `evidence_file`: 文件（multipart/form-data）
- `evidence_type`: 证据类型
- `evidence_source`: 证据来源
- `user_address`: 用户钱包地址
- `description`: 描述

**响应：**
```json
{
  "success": true,
  "evidence_hash": "sha256哈希",
  "signature": "签名",
  "tx_hash": "交易哈希",
  "explorer_url": "Etherscan链接",
  "evidence_data": {...},
  "timestamp": "时间戳"
}
```

### GET /api/health
健康检查接口

## 配置说明

### Turnkey 配置
1. 访问 [Turnkey](https://turnkey.com) 注册账户
2. 创建组织和项目
3. 生成 API 密钥（公钥、私钥、组织ID）
4. 设置签名钱包地址

### Sepolia 测试网
- **Chain ID**: 11155111
- **RPC URL**: https://rpc.sepolia.org
- **Block Explorer**: https://sepolia.etherscan.io
- **Faucet**: https://sepoliafaucet.com

### MetaMask 配置
在 MetaMask 中添加 Sepolia 网络：
- 网络名称: Sepolia
- RPC URL: https://rpc.sepolia.org
- Chain ID: 11155111
- 货币符号: ETH

## 文件结构

```
spoon-core/
├── backend/                 # Flask 后端
│   ├── app.py              # 主应用
│   └── requirements.txt    # 依赖
├── frontend/               # Web 前端
│   └── index.html          # 主页面
├── start_system.py         # 启动脚本
├── .env.example           # 环境配置示例
└── README.md              # 说明文档
```

## 安全注意事项

- 🔐 私钥和 API 密钥请妥善保管，不要提交到版本控制
- 🧪 Sepolia 是测试网络，不会产生真实费用
- 📋 建议先在测试环境中验证功能
- 🔍 所有上链交易都可以通过 Etherscan 查看

## 故障排除

### 连接钱包失败
- 确保安装了 MetaMask
- 检查是否连接到 Sepolia 网络
- 刷新页面重试

### 上传失败
- 检查文件大小是否过大
- 确认后端服务正在运行
- 查看浏览器控制台错误信息

### Turnkey 连接失败
- 验证 API 密钥配置
- 检查网络连接
- 确认 Turnkey 账户状态

## 开发说明

### 扩展功能
- 添加更多文件类型支持
- 实现批量上传
- 添加证据搜索功能
- 集成 IPFS 存储

### 自定义样式
修改 `frontend/index.html` 中的 CSS 样式来自定义界面外观。

## 许可证

本项目采用 MIT 许可证。