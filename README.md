# 🧩 HTML + AI 原型 → 本地预览 → Vercel 托管 → Justinmind 动态引用

完整可落地的原型管理流程文档，包含图书借阅系统四个完整页面代码、Vercel 配置、JIM 用法。

---

## 📁 一、目录结构

```
原型设计/
├─ README.md              # 本文档
├─ index.html             # 原型索引页（列出所有原型入口）
├─ vercel.json            # Vercel 配置文件
└─ prototypes/
   └─ library/            # 图书借阅系统
      ├─ 1.0.0/           # 版本 1.0.0
      │  ├─ 1-login.html
      │  ├─ 2-library.html
      │  ├─ 3-book.html
      │  └─ 4-my.html
      └─ latest/          # 由 vercel.json 指向当前版本
```

---

## 🚀 二、快速开始

### 1. 本地预览

```bash
# 安装本地服务器（任选其一）
npm install -g http-server
# 或
npm install -g live-server

# 启动服务
http-server .
# 或
live-server .

# 访问
http://localhost:8080/prototypes/library/1.0.0/1-login.html
```

### 2. 部署到 Vercel

```bash
# 初始化 Git 仓库
git init
git add .
git commit -m "初始化原型系统"

# 推送到 GitHub
git remote add origin <your-repo-url>
git push -u origin main

# 登录 Vercel 并导入仓库
# 访问 https://vercel.com
# 选择 "Import Project"
# 框架选择 "Other"（静态站点）
```

部署完成后访问：

```
https://yourproj.vercel.app/prototypes/library/latest/1-login.html
```

---

## 🧠 三、Justinmind 集成

### 步骤：

1. **新建 Justinmind 项目**
2. **创建四个 Screen**：Login、Library、Book、My
3. **每个 Screen 拖入 Website 组件**
4. **填入对应 URL**：

| 页面    | URL                                                                       |
| ------- | ------------------------------------------------------------------------- |
| Login   | `https://yourproj.vercel.app/prototypes/library/latest/1-login.html`      |
| Library | `https://yourproj.vercel.app/prototypes/library/latest/2-library.html`    |
| Book    | `https://yourproj.vercel.app/prototypes/library/latest/3-book.html?id=b1` |
| My      | `https://yourproj.vercel.app/prototypes/library/latest/4-my.html`         |

> 💡 **关键优势**：所有页面都走 `/latest/`，下次发版只需改 `vercel.json`，JIM 无需改任何链接。

---

## 🔄 四、版本更新流程

### 发布新版本：

1. **修改 HTML 文件**
2. **新建版本目录**（如 `1.1.0/`）
3. **更新 `vercel.json` 的 rewrite 目标**：
   ```json
   {
     "source": "/prototypes/library/latest/(.*)",
     "destination": "/prototypes/library/1.1.0/$1"
   }
   ```
4. **提交并推送**：
   ```bash
   git add .
   git commit -m "发布 v1.1.0"
   git push
   ```
5. **Vercel 自动发布**
6. **JIM 打开预览 → 内容自动更新**

---

## 📋 五、功能清单

### 图书借阅系统包含：

- ✅ **登录页**（1-login.html）：学号 + 姓名登录
- ✅ **书库页**（2-library.html）：展示图书列表 + 搜索功能
- ✅ **详情页**（3-book.html）：图书详情 + 借阅功能
- ✅ **我的借阅**（4-my.html）：查看已借图书 + 归还功能

### 技术特性：

- ✅ 使用 **Tailwind CSS** 快速构建 UI
- ✅ **LocalStorage** 存储用户信息和借阅记录
- ✅ **纯前端实现**，无需后端
- ✅ **响应式设计**，支持移动端

---

## 🎯 六、扩展指南

### 添加新原型系统：

1. 在 `prototypes/` 下创建新文件夹（如 `crm/`）
2. 创建版本目录（如 `1.0.0/`）
3. 添加 HTML 页面
4. 更新 `vercel.json` 添加新的 rewrite 规则
5. 更新 `index.html` 添加新入口链接

### 示例：添加 CRM 系统

```bash
prototypes/
├─ library/
└─ crm/
   └─ 1.0.0/
      ├─ 1-dashboard.html
      ├─ 2-customers.html
      └─ 3-orders.html
```

在 `vercel.json` 中添加：

```json
{
  "source": "/prototypes/crm/latest/(.*)",
  "destination": "/prototypes/crm/1.0.0/$1"
}
```

---

## 🛠️ 七、配置说明

### vercel.json 配置项：

- **cleanUrls**: 去除 `.html` 后缀
- **trailingSlash**: 不添加尾部斜杠
- **headers**: 设置缓存策略和 CSP
- **rewrites**: 版本映射规则

### CSP 配置：

允许在 Justinmind 中嵌入：

```json
{
  "key": "Content-Security-Policy",
  "value": "frame-ancestors 'self' https://justinmind.com https://your-jim-host.example.com;"
}
```

---

## ✨ 八、你现在拥有

- ✅ 一个**完整可运行的原型系统**（4 个页面）
- ✅ Vercel 自动托管 / 动态更新 / 多版本管理
- ✅ Justinmind 里能直接可视化展示逻辑关系
- ✅ 后续所有原型（甚至不同产品）都可放同一个仓库统一管理

---

## 📞 常见问题

### Q: 如何在本地测试？

A: 使用 `http-server` 或 `live-server` 启动本地服务器。

### Q: 如何回滚版本？

A: 修改 `vercel.json` 中的 rewrite 目标，指向旧版本目录。

### Q: 如何添加静态资源？

A: 在版本目录下创建 `assets/` 文件夹，放入图片、CSS、JS 等文件。

### Q: JIM 中看不到页面？

A: 检查 CSP 配置，确保允许 Justinmind 域名嵌入。

---

## 📝 更新日志

- **2025-10-26**: 初始化项目，创建图书借阅系统 v1.0.0
