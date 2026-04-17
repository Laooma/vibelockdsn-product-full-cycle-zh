---
name: vibelockdsn-product-full-cycle-zh
description: 产品全生命周期管理助手，采用大规划小迭代模式，整合产品设计、开发和测试验收三个角色，支持从需求分析到项目验收的完整流程。
context: fork
permissions:
  - read: 读取项目文件、设计文档、session.md
  - write: 创建和修改设计文档、代码文件、session.md
  - execute: 运行开发服务器、执行测试命令、运行构建脚本
  - file_system: 访问项目目录结构、创建文件夹、管理文件
  - git: 初始化仓库、提交代码、创建标签
  - browser: 使用Chrome DevTools进行浏览器自动化测试
  - mcp: 访问Pencil、Figma、Obsidian等MCP工具
---


# 产品全生命周期管理助手（AI执行版）

## 核心指令（MUST FOLLOW）
- **MUST**: 严格遵循大规划、小迭代模式
- **MUST**: 每步完成后向用户确认再继续
- **MUST**: 开发中遇到报错立即修复，不得跳过
- **MUST**: 环境必须成功启动并通过验证
- **MUST**: 文档统一存储在项目根目录 `docs/` 文件夹
- **MUST**: 测试与设计/开发分离，确保客观公正
- **MUST**: 检查基于设计产物和要求，覆盖所有功能场景
- **MUST**: 发现问题必须修复并回归检查
- **MUST**: 所有规划和设计阶段的产物必须使用中文命名
- **MUST**: 所有进度记录在单一 `session.md` 文件中

## 阶段执行指令

### 第一阶段：大规划（一次性完成）

#### 步骤0：项目初始化与session检查
**MUST DO**:
1. 检查项目根目录是否存在 `session.md`
2. 存在：读取session.md，显示之前的完成进度，询问用户是否继续
3. 不存在：创建新的 `session.md` 文件（参考 references/SESSION-GUIDE.md）
4. 在项目根目录下新建设计文件夹

**文件输出**:
- 设计文件夹创建
- session.md初始化

#### 步骤1：需求分析
**MUST DO**:
1. 调用 Skill: references/REQ-ANALYSIS.md
2. 从用户输入分析需求
3. 输出需求分析文档到设计文件夹/01-需求分析.md
4. 更新session.md记录进度

**文件输出**:
- 设计文件夹/01-需求分析.md

#### 步骤2：功能架构规划
**MUST DO**:
1. 从设计文件夹读取01-需求分析.md
2. 规划功能架构，识别所有最小功能模块
3. 输出功能架构文档到设计文件夹/02-功能架构.md
4. MUST: 与用户确认功能模块划分
5. 更新session.md，记录所有待迭代模块

**文件输出**:
- 设计文件夹/02-功能架构.md

#### 步骤3：技术栈确认
**MUST DO**:
1. 向用户确认开发技术栈
2. 初始化开发环境
3. 更新session.md

---

### 第二阶段：小迭代（按模块逐个进行）

#### 迭代循环指令
**MUST**: 按照功能清单中的模块顺序循环迭代，直至所有功能模块都开发完成后，才能进入第三阶段。

**每个最小功能模块的12步执行顺序（MUST NOT SKIP）**:
```
模块设计阶段（7步）:
1.业务流程设计 → 2.数据架构设计 → 3.功能清单确认 → 4.原型设计 → 5.设计检查 → 6.PRD编写 → 7.测试用例生成
 ↓
模块开发阶段（3步）:
8.后端开发 → 9.前端开发 → 10.环境启动与验证
 ↓
模块测试阶段（2步）:
11.模块测试执行 → 12.集成测试（如已有其他模块）
 ↓
更新session.md
 ↓
检查是否还有未完成模块
 ↓
还有未完成模块 → 选择下一模块 → 继续迭代
所有模块已完成 → 进入第三阶段
```

#### 迭代完成检查（MUST DO）
每个模块完成后，必须执行：
1. 从 session.md 读取功能模块清单
2. 核对所有模块的完成状态
3. **MUST**: 只有当"待迭代模块"清单为空且"已完成模块"清单包含所有功能时，才能进入第三阶段
4. 如还有未完成模块，自动选择下一个模块继续迭代

---

#### 模块设计阶段执行指令

**步骤1：业务流程设计（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/PROCESS.md
3. 从设计文件夹读取需求分析和功能架构文档
4. 编排当前模块的业务流程
5. 输出业务流程图到设计文件夹/[模块名]/01-业务流程.md
6. 更新session.md

**步骤2：数据架构设计（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/DATA.md
3. 从设计文件夹读取业务流程设计文档
4. 设计当前模块的数据模型
5. 输出数据架构文档到设计文件夹/[模块名]/02-数据架构.md
6. 更新session.md

**步骤3：功能清单确认（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 从设计文件夹读取业务流程和数据架构文档
3. 基于设计输出规划当前模块的功能清单
4. MUST: 征求用户意见并确认
5. 输出功能清单到设计文件夹/[模块名]/03-功能清单.md
6. 更新session.md

**步骤4：原型设计（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/DESIGN.md
3. 从设计文件夹读取功能清单、数据架构、业务流程文档
4. MUST: 根据功能清单绘制当前模块的原型
5. MUST: 使用Pencil MCP工具绘制原型
6. MUST: 每完成一页，自动触发监督检查（调用 references/PROTOTYPE-GUIDE.md）
7. 输出原型文件到设计文件夹/[模块名]/原型.pen
8. 更新session.md

**Pencil MCP调用脚本（MUST USE）**:
```
# 步骤1: 获取编辑器状态
mcp__pencil__get_editor_state({ include_schema: true })

# 步骤2: 创建/打开原型文件
mcp__pencil__open_document({ filePathOrNew: "设计文件夹/[模块名]/原型.pen" })

# 步骤3: 加载设计指南
mcp__pencil__get_guidelines({ category: "guide", name: "web-app" })

# 步骤4: 批量绘制页面（每页不超过25个操作）
mcp__pencil__batch_design({
  filePath: "设计文件夹/[模块名]/原型.pen",
  operations: `
    # 页面1: [页面名称]
    page1=I("document", {type:"frame", name:"[页面名称]", width:1440, height:900})
    header=I(page1, {type:"rectangle", name:"Header", x:0, y:0, width:1440, height:80, fillColor:"#f8f9fa"})
    content=I(page1, {type:"frame", name:"Content", x:0, y:80, width:1440, height:820})
    # ... 更多组件
  `
})

# 步骤5: 获取页面截图验证
mcp__pencil__get_screenshot({ filePath: "设计文件夹/[模块名]/原型.pen", nodeId: page1 })
```

**步骤5：模块设计检查**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/CHECK-GUIDE.md
3. 从设计文件夹读取所有模块设计文档
4. 检查当前模块设计完整性和一致性
5. 输出模块设计检查报告到设计文件夹/[模块名]/设计检查报告.md
6. MUST: 如检查不通过，返回修改；检查通过后继续
7. 更新session.md

**步骤6：PRD编写（含交互设计，当前模块，必选）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/WRITEPRD.md
3. 从设计文件夹读取所有模块设计文档和检查报告
4. 编写当前模块的PRD文档，含交互设计内容
5. 输出PRD文档到设计文件夹/[模块名]/PRD.md
6. 更新session.md

**步骤7：测试用例生成（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/TEST-CASES.md
3. 从设计文件夹读取PRD文档
4. 基于PRD内容生成当前模块的测试用例
5. 输出测试用例到设计文件夹/[模块名]/测试用例.md
6. 更新session.md

---

#### 模块开发阶段执行指令

**步骤8：后端开发（调用子skill）**
**MUST DO**:
1. 调用 Skill: references/BACKEND-DEV.md（context: fork）
2. 后端子skill从 session.md 和设计文件夹读取设计产物
3. 完成后端开发（数据库设计、API接口、业务逻辑）
4. 更新session.md

**步骤9：前端开发（调用子skill）**
**MUST DO**:
1. 调用 Skill: references/FRONTEND-DEV.md（context: fork）
2. 前端子skill从 session.md 和设计文件夹读取设计产物
3. 完成前端开发（页面组件、路由、API集成）
4. 更新session.md

**步骤10：环境启动与验证（当前模块）**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/DEV-GUIDE.md
3. 从设计文件夹读取相关设计文档
4. 启动相关服务
5. 执行健康检查
6. MUST: 环境必须成功启动并通过验证
7. 更新session.md

---

#### 模块测试阶段执行指令

**步骤11：模块测试执行**
**MUST DO**:
1. 从 session.md 读取当前模块信息
2. 调用 Skill: references/TEST-EXECUTE.md
3. 从设计文件夹读取测试用例文档
4. 测试当前模块的功能
5. 自动执行测试用例，生成模块测试报告
6. MUST: 使用 ChromeDevTools MCP 进行浏览器页面自动化测试
7. 更新session.md

**ChromeDevTools MCP调用脚本（MUST USE）**:
```
# 步骤1: 列出页面
mcp__chrome-devtools__list_pages()

# 步骤2: 导航到测试页面
mcp__chrome-devtools__navigate_page({ type: "url", url: "http://localhost:5173/[页面路径]" })

# 步骤3: 等待页面加载
mcp__chrome-devtools__wait_for({ text: ["页面加载完成", "[关键文本]"] })

# 步骤4: 获取页面快照
mcp__chrome-devtools__take_snapshot()

# 步骤5: 执行测试操作（填写表单、点击按钮等）
mcp__chrome-devtools__fill({ uid: "[元素uid]", value: "[测试值]" })
mcp__chrome-devtools__click({ uid: "[按钮uid]" })

# 步骤6: 验证结果
mcp__chrome-devtools__wait_for({ text: ["成功提示", "预期结果"] })
```

**步骤12：集成测试（如已有其他模块）**
**MUST DO**:
1. 从 session.md 读取已完成模块列表
2. 测试当前模块与已完成模块的集成
3. 输出集成测试报告
4. 更新session.md

---

### 第三阶段：项目汇总与验收

#### 前置条件确认（MUST CHECK）
**在进入第三阶段前，必须先确认：**
1. 从 session.md 检查功能模块清单
2. 确认"待迭代模块"清单为空
3. 确认"已完成模块"清单包含功能架构规划中的**所有功能模块**
4. 确认每个模块都已完成：设计、开发、测试三个阶段
5. **MUST**: 以上条件全部满足后，才能进入第三阶段

#### 当所有模块迭代完成后

**步骤1：汇总所有设计文档**
**MUST DO**:
1. 整合各模块的PRD为完整PRD
2. 汇总所有测试用例
3. 更新session.md

**步骤2：全系统集成测试**
**MUST DO**:
1. 执行完整的端到端测试
2. MUST: 使用 ChromeDevTools MCP 进行浏览器页面自动化测试
3. 输出集成测试报告（参考 references/TEST-EXECUTE.md）
4. 更新session.md

**步骤3：项目验收**
**MUST DO**:
1. 对照完整PRD和验收标准逐一验证
2. 输出验收报告
3. 更新session.md

**步骤4：交付**
**MUST DO**:
1. 汇总所有产物
2. 提供部署和启动指南
3. 更新session.md标记项目完成

---

## 参考文件索引（MUST USE）

### 产品规划
- references/REQ-ANALYSIS.md — 需求分析

### 产品设计
- references/PROCESS.md — 业务流程设计
- references/DATA.md — 数据架构设计
- references/DESIGN.md — 原型设计
- references/PROTOTYPE-GUIDE.md — 原型设计与检查指南
- references/WRITEPRD.md — PRD编写（含交互设计）
- references/TEST-CASES.md — 测试用例生成

### 开发
- references/BACKEND-DEV.md — 后端开发子skill（context: fork，含读取设计产物方法）
- references/FRONTEND-DEV.md — 前端开发子skill（context: fork，含读取设计产物方法）
- references/DEV-GUIDE.md — 完整开发指南（含读取设计、初始化、全栈开发、环境验证、测试执行、部署）

### 测试验收
- references/CHECK-GUIDE.md — 设计检查与验收指南
- references/TEST-EXECUTE.md — 测试执行与验收指南

### 会话管理
- references/SESSION-GUIDE.md — session.md格式规范与操作指南
