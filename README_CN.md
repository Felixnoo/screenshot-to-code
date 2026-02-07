# 📸 Screenshot-to-Code 中文使用指南

**Screenshot-to-Code** 是一个可以将截图、设计稿甚至屏幕录像转换为干净代码（HTML/Tailwind/React/Vue 等）的 AI 工具。

## 1. 准备工作 (Prerequisites)

在开始之前，您需要准备以下内容：

1.  **API Key (必须)**：
    *   你需要至少一个 AI 模型的 API Key。推荐使用 **Anthropic (Claude 3.5 Sonnet/Opus)** 或 **OpenAI (GPT-4o)** 以获得最佳效果。
    *   也支持 **Google Gemini**。
2.  **环境依赖**：
    *   **Docker** (推荐方式，最简单)。
    *   或者手动安装：**Node.js** (>= 18), **Yarn**, **Python** (>= 3.10) 和 **Poetry**。

---

## 2. 安装与启动 (Installation)

你可以选择 **Docker 启动** (推荐) 或 **手动启动**。

### 方式一：使用 Docker (推荐)

这是最省心的运行方式，无需手动配置复杂的 Python 和 Node 环境。

1.  **配置 API Key**：
    在项目根目录下创建一个 `.env` 文件，并填入你的 Key：
    ```bash
    echo "OPENAI_API_KEY=sk-你的OpenAI密钥" > .env
    # 或者如果你用 Claude
    echo "ANTHROPIC_API_KEY=sk-ant-你的Claude密钥" >> .env
    # 或者如果你用 Gemini
    echo "GEMINI_API_KEY=你的Gemini密钥" >> .env
    ```

2.  **启动容器**：
    ```bash
    docker-compose up -d --build
    ```

3.  **访问应用**：
    打开浏览器访问 `http://localhost:5173`。

4.  **停止容器**：
    当你不再需要使用时，可以运行以下命令停止并移除容器：
    ```bash
    docker-compose down
    ```

---

### 方式二：手动本地运行

如果你需要修改代码或调试，可以使用这种方式。

#### 1. 启动后端 (Backend)

```bash
cd backend
poetry install
poetry shell
# 配置 API Key
export OPENAI_API_KEY=sk-你的密钥
# 启动后端服务
poetry run uvicorn main:app --reload --port 7001
```

#### 2. 启动前端 (Frontend)

```bash
cd frontend
yarn install
yarn dev
```

访问 `http://localhost:5173`。

---

## 3. 使用说明 (Usage)

### 🖼️ 场景一：图片转代码 (Image to Code)

1.  **上传图片**：直接将图片拖拽到网页主区域。
2.  **选择技术栈**：在顶部设置栏中选择生成的代码类型（如 `HTML + Tailwind`, `React + Tailwind` 等）。
3.  **等待生成**：AI 会实时输出代码并提供右侧预览。
4.  **迭代修改**：在底部对话框输入修改指令，如“把按钮改为蓝色”。

### 🎥 场景二：录屏/视频转代码 (Video to Code)

1.  **录制视频**：录制一段简短的网站操作视频（.mp4 或 .mov）。
2.  **上传视频**：在应用界面上传视频文件。
3.  **生成原型**：系统会将视频拆解为关键帧，AI 分析并生成包含交互逻辑的代码。
    *注意：此功能为实验性，消耗 Token 较多。*

---

## 4. 常见配置与技巧

*   **更换模型**：点击设置图标（齿轮）可切换模型，推荐 **Claude 3.5 Sonnet**。
*   **设置代理**：若无法直接访问 API，可在设置中配置 `OpenAI Base URL`。
*   **Mock 模式**：若想在不消耗 Token 的情况下测试，启动后端时带上 `MOCK=true` 参数。

## 5. 常见问题排查

*   **端口冲突**：确保 7001 和 5173 端口未被占用。
*   **连接超时**：检查网络环境及 API Key 是否有效。
