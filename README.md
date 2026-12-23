# CppAIService — C++ AI 应用服务平台

基于 C++17 与 Muduo 网络库实现的 Web AI 对话服务端。项目使用自研轻量 HTTP 框架提供网页与 JSON 接口，集成大模型对话、多会话管理、知识库问答、MCP 工具调用、语音合成、图像分类以及基于 RabbitMQ 的聊天记录异步落库。

> 本项目为学习/技术实践项目，默认配置面向本机部署，未做生产级安全加固。

## 功能特性

- 用户注册、登录、注销；登录态基于内存会话与 Cookie
- 多轮 AI 对话：支持新建会话、历史会话列表、会话内消息记录
- 多模型接入：
  - 阿里百炼 `qwen-plus`
  - 豆包大模型
  - 阿里百炼知识库 RAG 应用
  - 大模型 + 本地工具调用（天气、时间查询）
- 聊天记录异步持久化：对话消息投递到 RabbitMQ，由后台消费者写入 MySQL；服务重启时从 MySQL 恢复历史会话
- 语音合成：调用百度语音合成接口，返回可播放音频地址
- 图像识别：基于 ONNX Runtime 加载 MobileNetV2 模型，对上传图片做分类
- 网页前端：登录/注册页、功能菜单页、AI 聊天页、图像识别页

## 技术栈

| 组件 | 用途 |
| --- | --- |
| C++17 / Muduo | 多线程 TCP 网络层 |
| 自研 HttpServer 模块 | HTTP 解析、路由、静态资源与 JSON 响应 |
| nlohmann/json | JSON 序列化与模型响应解析 |
| libcurl | 调用阿里百炼、豆包、百度语音等 HTTP 接口 |
| MySQL Connector/C++ | 用户与聊天记录持久化 |
| RabbitMQ + SimpleAmqpClient | 聊天记录异步落库队列 |
| OpenCV 4 | 上传图片解码与预处理 |
| ONNX Runtime | MobileNetV2 图像分类推理 |
| OpenSSL | 接口请求的 TLS 支持 |

## 项目结构

```
.
├── AIApps/
│   └── ChatServer/
│       ├── include/
│       │   ├── AIUtil/          AI 策略、会话、语音、图像识别、MQ 封装
│       │   ├── handlers/        各 HTTP 接口处理器
│       │   └── TokenBucket.h    令牌桶限流
│       ├── resource/
│       │   ├── config.json      提示词模板与 MCP 工具配置
│       │   ├── entry.html       登录/注册页
│       │   ├── menu.html        功能菜单页
│       │   ├── AI.html          AI 聊天页
│       │   ├── upload.html      图像识别页
│       │   └── NotFound.html    404 页面
│       └── src/
│           ├── main.cpp         服务入口、端口解析、MQ 消费线程
│           ├── ChatServer.cpp   数据库初始化与路由注册
│           ├── AIUtil/          模型策略与 AI 能力实现
│           └── handlers/        业务接口实现
├── HttpServer/                  轻量 HTTP 服务端/客户端实现
├── images/                      历史截图（与当前功能无关，可忽略）
└── CMakeLists.txt
```

## 环境依赖

项目面向 Linux 环境开发，需要 C++17 编译器与 CMake（>= 3.10），以及以下依赖：

- Muduo（安装到 `/usr/local`）
- MySQL Server 与 MySQL Connector/C++（`mysqlcppconn`）、MySQL client 库
- RabbitMQ Server 与 SimpleAmqpClient（依赖 rabbitmq-c）
- OpenSSL、libcurl
- OpenCV 4
- ONNX Runtime（CPU 版本即可）

### 依赖安装参考（Ubuntu/Debian）

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake pkg-config \
    libssl-dev libcurl4-openssl-dev libmysqlclient-dev \
    libmysqlcppconn-dev libopencv-dev librabbitmq-dev \
    mysql-server rabbitmq-server
```

Muduo 源码编译安装：

```bash
git clone https://github.com/chenshuo/muduo.git
cd muduo
mkdir -p build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

SimpleAmqpClient 源码编译安装（依赖 rabbitmq-c）：

```bash
git clone https://github.com/alanxz/SimpleAmqpClient.git
cd SimpleAmqpClient
mkdir -p build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

ONNX Runtime 需要从官方 Release 下载 Linux x64 版本，将其头文件与动态库放入 `/usr/local`：

```bash
# 解压后示例
sudo cp -r onnxruntime-linux-x64-*/include/* /usr/local/include/
sudo cp -r onnxruntime-linux-x64-*/lib/* /usr/local/lib/
sudo ldconfig
```

> `CMakeLists.txt` 中默认写死了部分路径，包括 `/usr/include/mysql-cppconn-8`、`/usr/local/lib` 以及 `/usr/lib/x86_64-linux-gnu/libopencv_*.so`。如果本机路径不同，需要相应修改 CMake 配置；缺少依赖时 CMake 配置或链接阶段会直接报错。

## 配置与外部服务准备

### 1. MySQL

服务端启动时会连接 MySQL 并初始化聊天记录缓存，默认连接信息硬编码在 `AIApps/ChatServer/src/ChatServer.cpp`：

| 配置项 | 默认值 |
| --- | --- |
| 地址 | `tcp://127.0.0.1:3306` |
| 用户名 | `root` |
| 密码 | `123456` |
| 数据库 | `ChatHttpServer` |

请先在 MySQL 中创建数据库和表：

```sql
CREATE DATABASE IF NOT EXISTS ChatHttpServer DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE ChatHttpServer;

CREATE TABLE IF NOT EXISTS users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(64) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS chat_message (
    id BIGINT NOT NULL COMMENT '用户ID',
    username VARCHAR(64) NOT NULL,
    session_id BIGINT NOT NULL COMMENT '会话ID',
    is_user TINYINT NOT NULL COMMENT '1=用户消息，0=AI消息',
    content LONGTEXT NOT NULL,
    ts BIGINT NOT NULL COMMENT '毫秒级时间戳',
    KEY idx_user_session_ts (id, session_id, ts)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

> 注意：`chat_message.id` 存储的是用户 ID，并非自增主键；`session_id` 由服务端生成，代码中以数值形式写入，因此表结构使用 `BIGINT`。

### 2. RabbitMQ

聊天消息通过 RabbitMQ 队列 `sql_queue` 异步写入 MySQL，默认连接信息位于 `AIApps/ChatServer/src/main.cpp` 与 `AIApps/ChatServer/src/AIUtil/MQManager.cpp`：

| 配置项 | 默认值 |
| --- | --- |
| 地址 | `localhost:5672` |
| 用户名 / 密码 | `guest` / `guest` |
| vhost | `/` |
| 队列 | `sql_queue`（durable） |

启动 RabbitMQ：

```bash
sudo systemctl start rabbitmq-server
```

`guest` 账号默认只允许本机访问；如果 RabbitMQ 部署在其他机器，需要修改上述源码中的连接参数并配置可用账号。

### 3. 环境变量

模型与语音能力依赖以下环境变量：

| 环境变量 | 用途 |
| --- | --- |
| `DASHSCOPE_API_KEY` | 阿里百炼 API Key，模型 1、3、4 使用 |
| `DOUBAO_API_KEY` | 豆包大模型 API Key，模型 2 使用 |
| `Knowledge_Base_ID` | 阿里百炼知识库应用 ID，模型 3 使用 |
| `BAIDU_CLIENT_ID` | 百度语音合成应用 API Key |
| `BAIDU_CLIENT_SECRET` | 百度语音合成应用 Secret Key |

> `AIHelper` 初始化时会默认创建模型 1 的策略对象，因此即使只使用豆包，也建议同时配置 `DASHSCOPE_API_KEY`，避免会话初始化失败。

### 4. 图像识别模型文件

图像分类功能使用本地模型文件，路径硬编码在 `AIApps/ChatServer/src/handlers/AIUploadSendHandler.cpp` 与 `AIApps/ChatServer/include/AIUtil/ImageRecognizer.h`：

| 文件 | 默认路径 |
| --- | --- |
| ONNX 模型 | `/root/models/mobilenetv2/mobilenetv2-7.onnx` |
| 类别标签 | `/root/imagenet_classes.txt` |

部署前请准备上述文件，或修改代码中的路径为实际存放位置。

## 构建

在仓库根目录执行：

```bash
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

构建完成后生成可执行文件 `build/http_server`。项目没有把 `http_server` 命名为 `CppAIService`，启动时请使用实际产物名。

## 启动

由于代码使用相对路径加载页面与配置（如 `../AIApps/ChatServer/resource/*.html`、`../AIApps/ChatServer/resource/config.json`），**需要在 `build/` 目录下启动**，且 `build/` 需与 `AIApps/` 位于同一层级：

```bash
cd build

export DASHSCOPE_API_KEY="your-dashscope-key"
export DOUBAO_API_KEY="your-doubao-key"
export Knowledge_Base_ID="your-knowledge-base-id"
export BAIDU_CLIENT_ID="your-baidu-client-id"
export BAIDU_CLIENT_SECRET="your-baidu-client-secret"

# 默认监听 80 端口，普通用户可使用 -p 指定其他端口
./http_server -p 8080
```

启动后访问：

- `http://127.0.0.1:8080/` 或 `http://127.0.0.1:8080/entry`：登录/注册页
- 登录成功后进入 `/menu`，可选择 AI 聊天或图像识别功能（对应 `AI.html`、`upload.html`）

启动前需确保 MySQL 与 RabbitMQ 均已运行，并且环境变量已配置完成。

## 模型说明

聊天页面通过 `modelType` 选择模型（请求 JSON 中为字符串，如 `"modelType":"1"`）：

| modelType | 模型/策略 | 说明 |
| --- | --- | --- |
| `1` | 阿里百炼 `qwen-plus` | 普通对话，需要 `DASHSCOPE_API_KEY` |
| `2` | 豆包 `doubao-seed-1-6-thinking-250715` | 普通对话，需要 `DOUBAO_API_KEY` |
| `3` | 阿里百炼知识库 RAG 应用 | 调用百炼知识库应用接口，需要 `DASHSCOPE_API_KEY`、`Knowledge_Base_ID` |
| `4` | 阿里百炼 + 本地工具 | 支持本地天气、时间查询工具调用，需要 `DASHSCOPE_API_KEY` |

提示词模板与工具配置位于 `AIApps/ChatServer/resource/config.json`，可按需修改。

## 接口说明

服务端通过 Cookie 维护登录会话，除登录、注册外，其余页面与接口需先登录。

| 方法 | 路径 | 说明 | 主要参数 |
| --- | --- | --- | --- |
| GET | `/`、`/entry` | 登录/注册页 | 无 |
| POST | `/register` | 用户注册 | `username`、`password` |
| POST | `/login` | 用户登录 | `username`、`password` |
| POST | `/user/logout` | 注销当前登录 | 无 |
| GET | `/menu` | 功能菜单页 | 无 |
| GET | `/chat` | AI 聊天页 | 无 |
| GET | `/upload` | 图像识别页 | 无 |
| GET | `/chat/sessions` | 获取当前用户的历史会话列表 | 无 |
| POST | `/chat/send-new-session` | 创建新会话并发送首条消息 | `question`、`modelType`（默认 `"1"`） |
| POST | `/chat/send` | 在已有会话中继续对话 | `sessionId`、`question`、`modelType` |
| POST | `/chat/history` | 获取指定会话的历史消息 | `sessionId` |
| POST | `/chat/tts` | 文本转语音 | `text`，返回音频 `url` |
| POST | `/upload/send` | 图像分类识别 | `filename`、`image`（Base64） |

接口均使用 JSON 请求/响应。登录成功：

```json
{"success": true, "userId": 1}
```

注册成功：

```json
{"status": "success", "message": "Register successful", "userId": 1}
```

创建会话并发送消息成功：

```json
{"success": true, "sessionId": "1767073057977432100", "Information": "..."}
```

查询历史消息成功：

```json
{"success": true, "history": [{"is_user": true, "content": "你好"}]}
```

语音合成成功：

```json
{"success": true, "url": "https://..."}
```

图像识别成功：

```json
{"success": "ok", "filename": "cat.jpg", "class_name": "tabby", "confidence": 0.95}
```

> 会话 ID 在服务端内部及数据库中为数值，接口部分字段可能以字符串形式返回；前端会按字符串处理。

> 聊天消息发送后由 RabbitMQ 消费者异步写入数据库，接口返回不等待落库完成；服务重启时会从 `chat_message` 表恢复历史会话。

## 已知限制

- 数据库地址、账号密码、RabbitMQ 地址、模型文件路径均硬编码在源码中，尚未抽离到配置文件或环境变量
- 用户密码明文存储；注册 SQL 使用字符串拼接，未做参数化处理，存在注入风险，不适合直接用于生产环境
- `AIHelper` 构造函数中会打印部分调试信息到标准输出
- 仅支持本机单进程部署，未实现多实例共享登录态与限流状态
- 图像识别页依赖固定路径的 ONNX 模型与标签文件，更换模型需同步调整路径与预处理逻辑
- 仓库 `images/` 目录下为旧项目截图，与当前 AI 服务界面无关

## 说明

- 请使用 `bash`/shell 执行上述命令，确保环境变量在启动进程前已导出
- 如需调整默认端口、资源路径、模型参数，请参考 `AIApps/ChatServer/src/main.cpp`、`ChatServer.cpp` 与 `resource/config.json`
