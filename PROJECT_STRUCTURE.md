# 项目结构

```
children-literacy-generator/
├── index.html              # 主页面入口（应用首页）
├── README.md               # 项目使用说明文档
├── PROJECT_STRUCTURE.md    # 本文件（项目结构说明）
├── start.sh                # 快速启动脚本（macOS/Linux）
├── css/                    # 样式文件目录
│   ├── style.css          # 主样式文件（布局、响应式、基础样式）
│   └── components.css     # 组件样式文件（动画、交互元素）
└── js/                     # JavaScript文件目录
    ├── utils.js           # 工具函数库（存储、消息、下载等）
    ├── prompt-generator.js # 提示词生成器（AI词汇库、提示词模板）
    ├── api.js             # API调用模块（Nano Banana Pro接口）
    └── app.js             # 主应用逻辑（事件处理、UI交互）
```

## 文件说明

### HTML文件
- `index.html` - 主应用页面，包含所有UI元素

### CSS文件
- `css/style.css` - 基础样式、布局、响应式设计
- `css/components.css` - 组件样式、动画效果、交互元素

### JavaScript文件
- `js/utils.js` - 通用工具函数（存储、消息、下载等）
- `js/prompt-generator.js` - AI提示词生成器和词汇库管理
- `js/api.js` - Nano Banana Pro API接口封装
- `js/app.js` - 应用主逻辑和事件处理

### 其他文件
- `README.md` - 详细的使用说明文档
- `start.sh` - 一键启动脚本

## 运行方法

1. 直接用浏览器打开 `index.html`
2. 或使用启动脚本：`./start.sh`（macOS/Linux）
3. 或使用Python服务器：`python3 -m http.server 8000`