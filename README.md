# 🌙 梦境博物馆 - 完整原型演示

**梦境博物馆**是一款创新的 AI 驱动型应用，将您的梦境转化为艺术作品，并通过深度心理分析帮助您了解自己的潜意识世界。

## 📱 项目概述

这是"梦境博物馆"APP的**完整交互原型**，包含以下核心功能：

| 功能模块 | 说明 |
|---------|------|
| **首页** | 欢迎区、快速操作、最近梦境 |
| **梦境记录** | 语音/文字记录、补充信息、标签分类 |
| **生成进度** | 多步骤追踪、实时更新 |
| **个人博物馆** | 梦境作品集、统计数据 |
| **控梦学院** | 清醒梦训练课程、打卡系统 |
| **梦境社区** | 瀑布流展示、用户互动、点赞评论 |
| **个人资料** | 用户信息、统计、活动记录 |

## 🚀 快速开始

### 方式一：GitHub Pages（推荐）

1. **Fork 或 Clone 此仓库**
   ```bash
   git clone https://github.com/hermanhe66/dream-museum-prototype.git
   cd dream-museum-prototype
   ```

2. **启用 GitHub Pages**
   - 进入仓库的 **Settings**
   - 找到 **Pages** 选项
   - 在 **Source** 中选择 **main** 分支
   - 点击 **Save**

3. **访问您的网站**
   - GitHub Pages 会自动为您生成一个链接：`https://hermanhe66.github.io/dream-museum-prototype`
   - 点击 `index.html` 即可进入原型演示中心

### 方式二：本地预览

如果您想在本地测试，可以使用 Python 的简单 HTTP 服务器：

```bash
# Python 3
python3 -m http.server 8000

# 然后在浏览器中访问
# http://localhost:8000
```

### 方式三：在线部署（Netlify/Vercel）

如果您想使用其他托管服务：

1. **Netlify Drop**：直接拖拽此文件夹到 [Netlify Drop](https://app.netlify.com/drop)
2. **Vercel**：连接您的 GitHub 仓库到 [Vercel](https://vercel.com/)

## 📁 项目结构

```
dream-museum-prototype/
├── index.html                    # 原型导航中心（首页）
├── app-prototype.html            # 完整APP交互原型（推荐体验）
├── community-prototype.html      # 社区与个人资料页面
├── hifi-prototype.html           # 高保真详情页
├── README.md                     # 项目说明（本文件）
├── prd.md                        # 产品需求文档
├── app-guide.md                  # APP原型设计指南
├── prototype-guide.md            # 高保真原型设计指南
└── market-research.md            # 市场调研报告
```

## 🎯 核心体验

### 推荐体验路径

1. **打开首页**：访问 `index.html`
2. **进入 APP 原型**：点击"完整APP原型"卡片
3. **体验完整流程**：
   - 点击底部导航栏切换页面
   - 尝试"语音记录"或"文字记录"功能
   - 浏览"社区"和"我的"页面
   - 查看"个人博物馆"和"控梦学院"

### 页面导航

| 页面 | 入口 | 说明 |
|------|------|------|
| 首页 | `index.html` | 原型演示中心导航 |
| APP 原型 | `app-prototype.html` | 完整的手机应用体验（推荐） |
| 社区与资料 | `community-prototype.html` | 社区功能展示 |
| 高保真设计 | `hifi-prototype.html` | 详情页与数据可视化 |

## ✨ 设计特性

- **真实手机框架**：375x812px iPhone 标准尺寸
- **完整页面导航**：底部标签栏快速切换 5 个功能模块
- **流畅交互动画**：页面过渡、按钮反馈、加载动画
- **梦幻视觉设计**：深紫色渐变背景、玻璃态效果
- **响应式内容**：所有内容都基于 375px 宽度设计

## 📚 文档

项目包含完整的产品文档：

- **prd.md** - 完整的产品需求文档，包括产品定位、市场分析、功能模块、用户路径、技术方案、变现模式
- **app-guide.md** - APP 原型的设计指南，包括页面架构、设计系统、用户流程
- **prototype-guide.md** - 高保真原型的设计指南，包括设计理念和交互特性
- **market-research.md** - 市场调研报告，包括竞品分析和机会点

## 🔧 技术栈

- **HTML5** - 语义化标记
- **Tailwind CSS** - 实用优先的 CSS 框架
- **JavaScript** - 交互逻辑
- **Chart.js** - 数据可视化（在高保真页面中使用）

## 🌐 部署后的永久链接

部署完成后，您将获得一个永久的访问链接：

```
https://hermanhe66.github.io/dream-museum-prototype
```

您可以将此链接分享给团队、投资者或用户。

## 📝 使用说明

### 第一次访问

1. 打开 `https://hermanhe66.github.io/dream-museum-prototype`
2. 您会看到原型演示中心首页
3. 点击"完整APP原型"进入交互演示

### 交互操作

- **点击导航**：在手机框架底部点击不同的 Tab 切换页面
- **点击按钮**：所有按钮都是可交互的，会切换到对应的页面
- **滚动内容**：在内容区域可以上下滚动查看更多内容

## 🎨 自定义修改

如果您想修改原型的内容或样式：

1. 克隆或下载此仓库
2. 用文本编辑器打开相应的 HTML 文件
3. 修改内容或样式
4. 提交更改到 GitHub（如果使用 GitHub Pages）

## 💡 常见问题

**Q: 如何在 GitHub Pages 上启用此项目？**
A: 进入仓库 Settings → Pages，选择 main 分支作为 source，点击 Save 即可。

**Q: 如何在本地预览？**
A: 使用 `python3 -m http.server 8000` 启动本地服务器，然后访问 `http://localhost:8000`。

**Q: 可以修改原型内容吗？**
A: 完全可以！所有 HTML 文件都可以编辑。修改后提交到 GitHub 即可自动更新。

**Q: 如何分享此原型？**
A: 直接分享 GitHub Pages 链接（`https://hermanhe66.github.io/dream-museum-prototype`）即可。

## 📞 支持

如有任何问题或建议，欢迎在 GitHub 上提交 Issue。

## 📄 许可证

此项目为原型演示项目，仅供学习和参考使用。

---

**🌙 梦境博物馆 - 探索梦境的艺术与科学**

由 Manus AI 设计与开发
