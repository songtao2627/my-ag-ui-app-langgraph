# CopilotKit <> LangGraph 启动模板

这是一个使用 [LangGraph](https://www.langchain.com/langgraph) 和 [CopilotKit](https://copilotkit.ai) 构建AI智能体的启动模板。它提供了一个现代化的 Next.js 应用程序，集成了 LangGraph 智能体，可以在此基础上进行开发。

## 前置要求

- Node.js 18+ 
- Python 3.8+
- 以下任一包管理器：
  - [pnpm](https://pnpm.io/installation) （推荐）
  - npm
  - [yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable)
  - [bun](https://bun.sh/)
- OpenAI API 密钥（用于 LangGraph 智能体）

> **注意：** 此仓库忽略锁文件（package-lock.json、yarn.lock、pnpm-lock.yaml、bun.lockb），以避免不同包管理器之间的冲突。每个开发者应使用其首选的包管理器生成自己的锁文件。之后，请确保从 .gitignore 中删除它。

## 快速开始

1. 使用你首选的包管理器安装依赖：
```bash
# 使用 pnpm（推荐）
pnpm install

# 使用 npm
npm install

# 使用 yarn
yarn install

# 使用 bun
bun install
```

> **注意：** 安装包依赖时也会通过 `install:agent` 脚本安装智能体的 Python 依赖。

2. 设置你的 OpenAI API 密钥：
```bash
echo 'OPENAI_API_KEY=your-openai-api-key-here' > agent/.env
```

3. 启动开发服务器：
```bash
# 使用 pnpm
pnpm dev

# 使用 npm
npm run dev

# 使用 yarn
yarn dev

# 使用 bun
bun run dev
```

这将同时启动 UI 和智能体服务器。

## 可用脚本
以下脚本也可以使用你首选的包管理器运行：
- `dev` - 在开发模式下启动 UI 和智能体服务器
- `dev:debug` - 启动开发服务器并启用调试日志
- `dev:ui` - 仅启动 Next.js UI 服务器
- `dev:agent` - 仅启动 LangGraph 智能体服务器
- `build` - 构建用于生产的 Next.js 应用程序
- `start` - 启动生产服务器
- `lint` - 运行 ESLint 进行代码检查
- `install:agent` - 安装智能体的 Python 依赖

## 文档说明

主要的 UI 组件位于 `src/app/page.tsx`。你可以：
- 修改主题颜色和样式
- 添加新的前端操作
- 自定义 CopilotKit 侧边栏外观

## 📚 文档资源

- [LangGraph 文档](https://langchain-ai.github.io/langgraph/) - 了解更多关于 LangGraph 及其功能
- [CopilotKit 文档](https://docs.copilotkit.ai) - 探索 CopilotKit 的功能
- [Next.js 文档](https://nextjs.org/docs) - 了解 Next.js 功能和 API
- [YFinance 文档](https://pypi.org/project/yfinance/) - 金融数据工具

## 贡献

欢迎提交问题和功能增强请求！这个启动模板设计为易于扩展。

## 许可证

本项目采用 MIT 许可证 - 详情请参阅 LICENSE 文件。

## 故障排除

### 智能体连接问题
如果你看到"我无法连接到我的工具"，请确保：
1. LangGraph 智能体在端口 8000 上运行
2. 你的 OpenAI API 密钥设置正确
3. 两个服务器都成功启动

### Python 依赖问题
如果遇到 Python 导入错误：
```bash
npm install:agent
```