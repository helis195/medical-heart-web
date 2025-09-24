# 医学影像分析系统 (Medical Heart Web)

## 🎯 项目概述

这是一个融合多模态大语言模型的医学影像分割平台，专注于2D医学影像的分析、分割和处理。系统创新性地集成了**通义千问VL多模态大模型**和**DeepSeek大语言模型**，实现了图像理解和健康建议生成的智能化处理。

### ✨ 核心特性

- 🧠 **AI驱动的医学图像分析**：利用通义千问VL多模态大模型进行图像内容智能识别与解析
- 💡 **智能化健康建议生成**：基于DeepSeek大语言模型提供专业、个性化的健康建议
- 📊 **数据集管理**：支持2D医学影像数据集的上传、验证和管理
- 🎯 **模型训练**：支持基于选定数据集的模型训练，包括超参数配置
- 🔍 **影像分割**：支持使用训练好的模型进行医学影像分割
- 📝 **操作历史**：记录用户的操作历史，方便追踪和回顾
- 🔄 **评估反馈**：提供模型评估和反馈功能，帮助改进模型效果
- 👥 **用户管理**：支持用户注册、登录和权限管理

## 🏗️ 系统架构

采用前后端分离的微服务架构，包含四个核心组件：

```
┌───────────┐      HTTP      ┌─────────────┐      HTTP      ┌─────────────┐
│           │  ───────────>  │             │  ───────────>  │             │
│  web-vue  │                │web-springboot│                │  web-flask  │
│  (前端)    │  <───────────  │   (后端)     │  <───────────  │  (算法端)    │
└───────────┘                └─────────────┘                └─────────────┘
      │                             │                             │
      │                             │                             │
      │                             ▼                             │
      │                      ┌─────────────┐                     │
      │                      │             │                     │
      └─────────────────────>│  web-file   │<────────────────────┘
                             │ (文件服务)   │
                             └─────────────┘
```

### 🔧 技术栈

| 组件 | 技术栈 | 端口 | 功能 |
|------|--------|------|------|
| **前端** | Vue 3 + TypeScript + Element Plus + Vite | 3000 | 用户界面和交互 |
| **后端** | Java 17 + Spring Boot 3.2.1 + MyBatis Plus | 8080 | 业务逻辑和数据管理 |
| **算法端** | Python + Flask + OpenCV + PyTorch | 5000 | 图像处理和AI模型服务 |
| **文件服务** | Go (可执行文件) | 5001 | 文件存储和管理 |
| **数据库** | MySQL 8.0 | 3306 | 数据持久化 |

## 🚀 快速开始

### 📋 环境要求

- **Node.js**: >= 16.0
- **Java**: JDK 17
- **Python**: >= 3.8
- **MySQL**: >= 8.0
- **Git**: 用于代码管理

### 🛠️ 安装部署

#### 1. 克隆项目

```bash
git clone https://github.com/helis195/medical-heart-web.git
cd medical-heart-web
```

#### 2. 数据库初始化

```sql
-- 创建数据库
CREATE DATABASE gjq_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 导入初始化脚本
mysql -u root -p gjq_db < web-springboot/src/main/resources/db/init.sql
```

#### 3. 后端服务 (web-springboot)

```bash
cd web-springboot

# 修改数据库配置
# 编辑 src/main/resources/application.yml 中的数据库连接信息

# 编译并运行
mvn clean package
java -jar target/gjq-web-1.0.0.jar

# 或者直接使用Maven运行
mvn spring-boot:run
```

#### 4. 算法服务 (web-flask)

```bash
cd web-flask

# 创建conda虚拟环境 (推荐)
conda create -n medical-heart-web python=3.8
conda activate medical-heart-web

# 安装依赖
pip install -r requirements.txt

# 运行服务
python app.py
```

#### 5. 文件服务 (web-file)

```bash
cd web-file

# Windows
./web-file-service.exe

# Linux/Mac 需要相应的可执行文件
```

#### 6. 前端服务 (web-vue)

```bash
cd web-vue

# 安装依赖
npm install

# 开发模式运行
npm run dev

# 生产构建
npm run build
```

### 🔑 默认账号

系统提供以下默认账号：

| 账号 | 密码 | 角色 |
|------|------|------|
| admin | 123456 | 管理员 |
| test | 123456 | 普通用户 |

## 📚 使用指南

### 🖼️ 心脏图像分析

1. 登录系统后，点击"心脏图像分析"
2. 上传心脏医学影像（支持常见图像格式）
3. 系统会自动进行图像增强处理
4. 使用多模态AI模型分析图像内容
5. 生成专业的健康建议和报告

### 📁 数据集管理

1. 进入"数据集管理"页面
2. 上传符合规范的2D医学影像数据集
3. 系统会自动验证数据集结构和完整性
4. 查看数据集详情和统计信息

**数据集格式要求：**
```
dataset/
├── train/
│   ├── images/    # 训练图像
│   └── masks/     # 训练标签
└── val/
    ├── images/    # 验证图像
    └── masks/     # 验证标签
```

### 🎯 模型训练

1. 进入"模型管理"页面
2. 创建新模型，选择数据集
3. 配置训练超参数：
   - **输入通道数**：测试数据集使用 `1`（灰度图像）
   - **类别数量**：测试数据集使用 `2`（背景 + 目标区域）
   - 其他参数根据需要调整
4. 启动训练并监控进度
5. 查看训练结果和评估指标

### 🔍 影像分割

1. 选择已训练完成的模型
2. 上传待分割的医学影像
3. 查看分割结果和可视化展示

## 📖 API文档

### 后端API

服务启动后访问：`http://localhost:8080/api/swagger-ui.html`

### 主要接口

| 模块 | 接口 | 描述 |
|------|------|------|
| 用户管理 | `/api/user/*` | 用户注册、登录、权限管理 |
| 数据集 | `/api/dataset/*` | 数据集上传、验证、管理 |
| 模型 | `/api/model/*` | 模型训练、评估、管理 |
| 心脏分析 | `/api/heart/*` | 心脏图像分析和健康建议 |
| 文件服务 | `/api/file/*` | 文件上传、下载、管理 |

## 🎨 核心功能详解

### 🧠 多模态AI分析

系统集成了最新的多模态大语言模型技术：

#### 通义千问VL多模态大模型
- 实现从图像到文本的高级语义理解
- 自动识别心脏医学影像中的关键结构和异常特征
- 提供专业、详细的医学影像描述

#### DeepSeek大语言模型
- 基于图像分析结果生成专业健康建议
- 提供结构化的健康指导
- 支持Markdown格式输出，提升可读性

### 🏥 医学图像处理流程

```mermaid
graph LR
    A[图像上传] --> B[图像增强]
    B --> C[多模态理解]
    C --> D[健康建议生成]
    D --> E[结果展示]
```

1. **图像增强**：使用OpenCV进行对比度增强和降噪处理
2. **多模态理解**：通义千问VL分析图像内容
3. **健康建议**：DeepSeek生成个性化建议
4. **结果展示**：Markdown格式化显示

### 🔄 模型训练流程

```mermaid
graph TD
    A[数据集上传] --> B[数据集验证]
    B --> C[训练配置]
    C --> D[模型训练]
    D --> E[评估指标]
    E --> F[模型部署]
```

## ⚠️ 注意事项

### 模型训练

- **测试数据集**：输入通道数设置为 `1`，类别数量设置为 `2`
- **自定义数据集**：
  - 保证目录结构与测试包一致
  - 图片和标签图格式名称需一致
  - 标签图必须是单通道图片（位深度=8）

### 数据集要求

- 支持2D医学影像处理
- 图像格式：常见的医学影像格式
- 标签格式：单通道灰度图像
- 目录结构：标准的train/val分割

### 系统限制

- 文件上传大小限制：800MB
- 支持的图像格式：PNG, JPG, JPEG, DICOM等
- 数据集验证：自动检查结构完整性

## 🛡️ 安全特性

- **JWT认证**：基于Token的身份验证
- **权限控制**：角色基础的访问控制
- **数据加密**：敏感数据加密存储
- **API安全**：内部服务间通信Token验证

## 📁 项目结构

```
medical-heart-web/
├── web-vue/                    # 前端项目
│   ├── src/
│   │   ├── api/               # API接口封装
│   │   ├── components/        # 公共组件
│   │   ├── views/            # 页面视图
│   │   ├── router/           # 路由配置
│   │   ├── stores/           # 状态管理
│   │   └── utils/            # 工具函数
│   └── package.json
├── web-springboot/            # 后端项目
│   ├── src/main/java/com/gjq/
│   │   ├── controller/       # 控制器
│   │   ├── service/          # 业务逻辑
│   │   ├── mapper/           # 数据访问
│   │   ├── entity/           # 实体类
│   │   └── config/           # 配置类
│   └── pom.xml
├── web-flask/                 # 算法服务
│   ├── algo/                 # 算法实现
│   ├── routes/               # 路由定义
│   ├── clients/              # 客户端
│   ├── utils/                # 工具函数
│   └── requirements.txt
├── web-file/                  # 文件服务
│   └── web-file-service.exe
├── 1项目介绍文档.md           # 详细项目文档
├── 3系统使用注意事项.txt      # 使用注意事项
└── README.md                  # 本文档
```

## 🤝 贡献指南

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📞 支持与反馈

- **Issue**: [GitHub Issues](https://github.com/helis195/medical-heart-web/issues)
- **讨论**: [GitHub Discussions](https://github.com/helis195/medical-heart-web/discussions)
- **邮箱**: 如有其他问题，请通过相关邮箱联系

## 🙏 致谢

感谢以下开源项目的支持：

- [Vue.js](https://vuejs.org/) - 渐进式JavaScript框架
- [Spring Boot](https://spring.io/projects/spring-boot) - Java应用开发框架
- [Flask](https://flask.palletsprojects.com/) - Python微框架
- [Element Plus](https://element-plus.org/) - Vue 3组件库
- [OpenCV](https://opencv.org/) - 计算机视觉库
- [PyTorch](https://pytorch.org/) - 机器学习框架

---

**📌 注意：本系统中的数据集、模型训练等功能针对深度学习分割模型U-Net进行；Qwen-VL和DeepSeek调用API接口，未经过微调训练。**