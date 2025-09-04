---
layout: two-cols-header
---

# 📄 Markdown转PPT工作流程

开发者友好的文档转演示流程，保持技术精度

::left::

## 📝 输入阶段

<div v-click="1" class="bg-blue-50 p-4 rounded-lg mb-4">

**典型输入**
```markdown
# API文档
## 认证方式  
## 核心接口
### GET /users
### POST /users
## 错误处理
## 最佳实践
```

**需求**: 内部技术分享，45分钟

</div>

<div v-click="2">

**需求分析师判断**
- 👥 受众：开发团队（技术背景强）
- 🎯 目标：知识传递和最佳实践分享  
- 🎨 风格：技术风格，代码展示重点
- ⏱️ 时长：45分钟 = 30-35页深度内容

</div>

## 🏗️ 结构化处理

<div v-click="3" class="bg-green-50 p-4 rounded-lg">

**内容策展人重构**
```
01-封面.md        # 标题和概述
02-认证方式.md    # 身份验证机制
03-核心接口.md    # API详细说明
04-代码示例.md    # 实际使用案例
05-错误处理.md    # 异常情况处理
06-最佳实践.md    # 经验和建议
07-总结.md        # 要点回顾
```

</div>

::right::

## 💻 技术增强

<div v-click="4" class="bg-cyan-50 p-4 rounded-lg mb-4">

**代码专家处理**

```typescript {monaco-run}
// 交互式API演示
const response = await fetch('/api/users', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + token,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ name: 'Alice' })
})

const user = await response.json()
console.log('Created user:', user)
```

**特色功能**
- 🎯 语法高亮 + 行号
- 🔄 Magic Move代码演进
- ⚡ Monaco实时编辑
- 🔗 TwoSlash类型提示

</div>

## 🎨 视觉优化

<div v-click="5" class="bg-purple-50 p-4 rounded-lg">

**针对技术内容的设计**
- 📐 `two-cols`布局：代码与说明并列
- 🖥️ `code-focused`布局：大篇幅代码展示
- 📊 流程图表：API调用时序图
- 🎭 渐进式披露：复杂概念分步解释

</div>

<div v-click="6" class="mt-4 text-center text-sm bg-gray-100 p-3 rounded">
💡 **技术演示优势**: 代码可执行、类型安全、实时反馈
</div>

<!--
Markdown转PPT是另一个常见的使用场景，特别适合开发者和技术团队。

输入通常是技术文档，比如API文档、开发指南等。这个例子中，用户提供了一个API文档的Markdown文件，需要做成内部技术分享。

需求分析师会识别出这是技术受众，所以风格应该偏重技术，代码展示是重点，45分钟的时长意味着可以包含更深入的内容。

内容策展人会重新组织Markdown结构。原始文档可能是平铺的章节，但演示需要更好的逻辑流：从概述到具体实现，从基础到高级，从理论到实践。

代码专家在这个场景中发挥重要作用：
- 为所有代码块添加完美的语法高亮
- 使用Monaco编辑器让代码可以现场编辑和运行
- 通过Magic Move展示代码的演进过程
- 集成TwoSlash提供TypeScript类型提示

视觉设计师会选择适合技术内容的布局：
- two-cols布局让代码和解释并列显示
- code-focused布局给代码更大的展示空间
- 添加流程图来解释复杂的API调用关系

最终的结果是一个技术精准、视觉专业的演示文稿，代码不仅好看，还能实际运行和交互。这对技术演示来说是巨大的优势。
-->