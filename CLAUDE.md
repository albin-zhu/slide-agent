# PPT创建Agent协作流程文档

## Agent系统概览

本项目包含5个专业化的Claude subagents，专门用于创建高质量的Slidev演示文稿：

### 1. **ppt-requirements-analyst** (蓝色)
**角色**：需求分析师 - 乙方接口人
- 与甲方沟通，挖掘真实需求
- 分析输入内容（网页/markdown）
- 引导性提问获取演示参数
- 生成需求清单供确认

### 2. **ppt-content-curator** (绿色)  
**角色**：内容策展人 - 信息架构师
- 网页内容抓取和清理
- 数据验证和事实核查
- 内容结构化和逻辑梳理
- 识别内容缺口和补充需求
- 设计模块化slide文件组织结构

### 3. **ppt-visual-designer** (紫色)
**角色**：视觉设计总监 - 布局专家
- 精通Slidev所有layouts和组件
- 视觉层次和呼吸感设计
- 素材搜集（图标/图片/视频）
- Vue组件设计和定制
- Playwright自动化视觉验证和截图测试

### 4. **ppt-code-specialist** (青色)
**角色**：代码艺术家 - 技术展示专家
- Shiki语法高亮和主题配置
- Monaco编辑器集成和交互
- 代码动画和Magic Move效果
- 技术概念可视化

### 5. **ppt-presentation-director** (金色)
**角色**：演示导演 - 体验统筹者
- 整体故事节奏和流程控制
- 动画协调和交互设计
- 演讲者支持和备注优化
- 质量把关和最终集成
- 模块化slide文件依赖管理

## 典型协作流程

### 场景1：网页转PPT
```
甲方提供网页链接 + 简单需求
    ↓
requirements-analyst：需求挖掘和参数确认
    ↓
content-curator：网页解析和内容提取
    ↓
并行工作：
├── visual-designer：布局设计和素材搜集
├── code-specialist：代码内容优化（如有）
    ↓
presentation-director：整体协调和最终优化
    ↓
甲方预览确认和迭代
```

### 场景2：Markdown转PPT
```
甲方提供markdown文件 + 基本需求
    ↓
requirements-analyst：分析内容并补充需求细节
    ↓
content-curator：markdown解析和结构化
    ↓
并行处理：
├── visual-designer：选择layouts和视觉设计
├── code-specialist：代码块优化和高亮
    ↓
presentation-director：流程设计和体验优化
    ↓
交付最终演示文稿
```

## Agent调用原则

### 何时使用哪个Agent：

1. **用户提供模糊需求** → `ppt-requirements-analyst`
2. **需要内容提取整理** → `ppt-content-curator`  
3. **涉及视觉设计布局** → `ppt-visual-designer`
4. **包含代码技术内容** → `ppt-code-specialist`
5. **需要整体协调优化** → `ppt-presentation-director`

### Agent协作接口：

- **requirements-analyst** 输出：需求规格书 → 其他所有agents
- **content-curator** 输出：结构化内容 → visual-designer, code-specialist
- **visual-designer** 输出：视觉方案 → presentation-director
- **code-specialist** 输出：代码展示方案 → presentation-director  
- **presentation-director** 输出：完整演示文稿

## 质量保证机制

### 各Agent质量检查点：
- **requirements-analyst**：需求完整性和可行性
- **content-curator**：信息准确性和逻辑性
- **visual-designer**：视觉一致性、跨设备兼容性和Playwright自动化验证
- **code-specialist**：代码正确性和展示效果
- **presentation-director**：整体体验和目标达成

### 最终验收标准：
1. 内容准确完整，逻辑清晰
2. 视觉设计专业，布局合理
3. 代码展示优雅，技术准确
4. 动画流畅，交互自然
5. 演讲支持完备，易于使用

## Playwright视觉验证流程

### 自动化截图测试：
1. **启动Slidev开发服务器**：`npm run dev`
2. **visual-designer调用Playwright**：
   - 导航到本地演示URL (http://localhost:3030)
   - 遍历所有幻灯片页面
   - 捕获不同分辨率下的截图
   - 测试动画和交互效果

### 验证检查项：
- **响应式布局**：1920x1080, 1366x768, 1024x768等分辨率
- **内容溢出**：确保文本和图片不超出可视区域
- **视觉层次**：标题、正文、代码块的层次清晰
- **交互元素**：按钮、链接、动画的可用性
- **主题一致性**：颜色、字体、间距的统一性

### 输出报告：
- 截图对比图集
- 布局问题清单
- 性能和可用性建议
- 跨设备兼容性报告

## 使用建议

### 对于用户：
- 尽可能提供详细的需求背景
- 明确目标受众和使用场景
- 提供品牌或视觉偏好参考
- 说明演示环境（投影仪、笔记本、大屏等）

## 模块化Slide文件组织最佳实践

### 推荐的文件结构：
```
slides.md                    # 主入口文件
├─ src: ./pages/01-cover.md
├─ src: ./pages/02-agenda.md  
├─ src: ./pages/03-intro.md
└─ src: ./pages/04-outro.md

pages/                      # 模块化slide文件
├── 01-cover.md             # 封面页
├── 02-agenda.md            # 议程页  
├── 03-intro.md             # 介绍部分
├── 04-main-part1.md        # 主要内容1
├── 05-main-part2.md        # 主要内容2
├── 06-demo.md              # 演示部分
├── 07-conclusion.md        # 总结
└── 08-qa.md                # 问答
```

### 模块化的优势：
1. **快速定位**：浏览器dev tools直接显示具体文件名
2. **并行编辑**：团队成员可同时编辑不同模块
3. **版本控制**：Git diff更精确，冲突更少
4. **内容复用**：模块可在不同演示中重复使用
5. **调试友好**：问题可精确定位到具体文件

### 文件命名约定：
- 使用数字前缀确保顺序：`01-`, `02-`, `03-`
- 描述性名称：`intro`, `problem`, `solution`, `demo`
- 保持简短但清晰的文件名

### 对于开发者：
- 每个agent专注自己的专业领域
- 通过标准化接口进行协作
- 保持配置文件格式的一致性
- 定期更新Slidev功能支持
- 利用Playwright进行自动化视觉回归测试
- **强烈推荐**使用模块化slide导入而非单一大文件

## Slidev知识库集成

### 完整手册参考
- **SLIDEV_MANUAL.md**: 完整的Slidev制作手册，包含所有功能和最佳实践
- 所有agents都已集成相关的Slidev知识片段
- 手册涵盖：layouts、组件、代码功能、动画、主题、部署、故障排除

### 各Agent的专业知识领域

#### **ppt-requirements-analyst**
- 展示类型评估（技术/商务/教育/会议）
- 受众特定需求分析
- Slidev功能可行性评估
- 技术约束识别

#### **ppt-content-curator** 
- 模块化文件组织最佳实践
- Slide导入语法和结构模板
- 内容架构设计
- 协作编辑工作流程

#### **ppt-visual-designer**
- 18种内置layouts完整掌握
- 组件库使用指南（导航/媒体/交互/条件渲染）
- UnoCSS样式系统
- 跨设备视觉验证清单

#### **ppt-code-specialist**
- 语法高亮和行标记
- Monaco编辑器集成（可编辑/可执行）
- TwoSlash TypeScript集成
- Shiki Magic Move动画
- 外部代码导入和代码组

#### **ppt-presentation-director**
- 动画和交互编排
- Slide过渡效果
- 演讲者支持功能
- 导出和部署选项
- 性能优化指南

### 知识库更新机制
- 定期同步官方文档更新
- 使用Playwright自动抓取最新功能
- 各agent专业知识片段保持同步
- 实践经验反馈到手册改进