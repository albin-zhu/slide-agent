# 🤖 AI驱动的PPT生成系统

[![Slidev](https://img.shields.io/badge/Slidev-Modern%20Presentations-blue)](https://sli.dev/)
[![Claude](https://img.shields.io/badge/Claude-AI%20Agents-orange)](https://claude.ai/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue)](https://www.typescriptlang.org/)

> 将任何内容转换为专业演示文稿的AI代理系统

## ✨ 核心特性

- 🎯 **5个专业AI代理** - 需求分析、内容策展、视觉设计、代码展示、演示导演
- ⚡ **效率提升10倍** - 从8小时缩短到30分钟
- 🎨 **零设计门槛** - AI自动处理布局、配色、动画效果
- 💻 **技术友好** - 完美支持代码高亮、语法展示、交互演示
- 📱 **跨设备适配** - 自动优化不同屏幕尺寸的显示效果

## 🚀 快速开始

### 方式1：直接体验演示
```bash
git clone git@lf.git.oa.mt:rd-efficiency/aigc/slide-agent.git
cd slide-agent
git checkout example
deno task dev
```

访问 http://localhost:3030 查看完整演示

### 方式2：开始制作PPT
```bash
git checkout -b my-presentation
```

在Claude Code中调用：
```
@agent-ppt-requirements-analyst 开始制作PPT
```

## 🎯 5个AI代理介绍

| 代理 | 职责 | 专长领域 |
|------|------|----------|
| 🔍 **需求分析师** | 深度需求挖掘 | 商业需求转技术规格 |
| 📚 **内容策展人** | 内容组织架构 | 信息提取和结构化 |  
| 🎨 **视觉设计师** | 专业视觉设计 | 18种布局+跨设备验证 |
| 💻 **代码专家** | 技术内容展示 | 语法高亮+交互演示 |
| 🎬 **演示导演** | 整体体验协调 | 动画编排+质量把控 |

## 📋 支持的输入格式

- **网页链接** → 自动抓取内容并生成结构化PPT
- **Markdown文档** → 直接转换为专业演示文稿
- **原始想法** → AI帮助组织成逻辑清晰的presentation
- **技术文档** → 优化代码展示和技术概念可视化

## 🎪 演示案例

访问演示版本可以看到：
- AI PPT系统完整介绍（18页）
- 5个AI代理详细功能展示
- 工作流程和协作机制
- 网页转PPT、Markdown转PPT实例
- 最佳实践和快速上手指南

## 🛠️ 技术栈

- **演示框架**: [Slidev](https://sli.dev/) - 现代化开发者友好的演示框架
- **AI代理**: Claude subagents - 专业化分工协作
- **样式系统**: UnoCSS - 原子化CSS框架
- **代码高亮**: Shiki + Monaco Editor - VS Code级别的代码展示
- **自动化测试**: Playwright - 跨设备视觉验证

## 📚 使用指南

### 基本工作流程

1. **需求分析** - 告诉需求分析师你要做什么类型的PPT
2. **内容输入** - 提供网页链接、文档或想法描述  
3. **AI处理** - 5个代理自动协作处理内容和设计
4. **预览调整** - 实时预览效果，根据需要微调
5. **导出分享** - 多格式导出，支持在线演示

### 高级特性

- **模块化架构** - 每页独立文件，便于维护和协作
- **代码演示** - 支持100+编程语言语法高亮
- **交互功能** - Monaco编辑器现场编程演示
- **动画效果** - 渐进式披露、Magic Move代码动画
- **演讲支持** - 演讲者备注、时间提醒、快捷导航

## 🎨 布局系统

Slidev提供18种专业布局：

- `center` - 居中重点展示
- `two-cols` - 左右双栏对比
- `cover` - 专业封面设计
- `image-right` - 图文并茂
- `quote` - 重点引用突出
- `code-focused` - 代码展示优化
- 更多布局详见[Slidev文档](https://sli.dev/builtin/layouts.html)

## 📖 详细文档

- [CLAUDE.md](./CLAUDE.md) - AI代理协作流程完整说明
- [SLIDEV_MANUAL.md](./SLIDEV_MANUAL.md) - Slidev制作手册和最佳实践
- [演示版本](http://localhost:3030) - 完整功能展示和使用教程

## 🤝 贡献指南

1. Fork本项目
2. 创建feature分支: `git checkout -b feature/amazing-feature`
3. 提交更改: `git commit -m 'Add some AmazingFeature'`
4. 推送分支: `git push origin feature/amazing-feature`  
5. 提交Pull Request

## 📧 反馈与支持

- 🐛 发现问题？请提交Issue
- 💡 有建议？欢迎讨论改进
- 📚 需要帮助？查看文档或联系团队

## 📄 许可证

本项目基于MIT许可证开源 - 详见 [LICENSE](LICENSE) 文件

---

<div align="center">

**🚀 让AI为你的想法插上翅膀，创造专业级演示文稿！**

[开始使用](#-快速开始) • [查看演示](http://localhost:3030) • [了解更多](./CLAUDE.md)

</div>