---
name: data-engineer
description: 基于功能模块/子模块设计数据库表结构和字段，输出数据库ER图。
context: fork
permissions:
  - read: 读取session.md、读取功能架构文档、读取业务流程文档
  - write: 创建数据架构文档、更新session.md
  - file_system: 访问设计文件夹、创建文件
  - obsidian: 使用Obsidian展示输出
  - json-canvas: 使用json-canvas绘制数据库ER图
---


# 数据架构设计指南（AI执行版）

## 前置条件（MUST READ）
- MUST: 从 session.md 读取当前阶段和模块信息
- MUST: 从设计文件夹读取功能架构文档（02-功能架构.md）
- MUST: 从当前模块文件夹读取业务流程设计文档（01-业务流程.md）

## 核心概念（MUST UNDERSTAND）
- **数据库表**：对应功能模块的核心实体
- **字段**：表中的具体属性
- **ER图**：数据库表之间的关系图

## 输出工具（MUST USE）
所有输出必须使用Obsidian展示。

## 设计步骤（MUST DO IN ORDER）
1. MUST: 直接按照功能模块/子模块拆解数据库表
2. MUST: 为每个表设计字段（包含字段名、类型、描述、约束）
3. MUST: 定义表之间的关系（主键、外键）
4. MUST: 使用json-canvas skill创建数据库ER图（必须调用json-canvas skill生成Canvas文件）

## 输出格式（MUST USE）
### 数据库表结构表：
| 功能模块 | 子模块 | 表名 | 字段名 | 数据类型 | 字段描述 | 约束 |
|---------|-------|------|-------|---------|---------|------|
| [模块] | [子模块] | [表名] | [字段] | [类型] | [描述] | [约束] |

### 数据库ER图：
- MUST: 必须使用json-canvas skill创建Canvas文件来展示ER图
- MUST: 通过连接线表示表之间的主键外键关系
- MUST: 每个表作为一个Canvas节点，包含表名和关键字段

## JSON Canvas ER图脚本（MUST USE）
```
# 创建ER图
使用 json-canvas skill 创建以下结构：
- 节点：每个数据库表一个节点
- 节点内容：表名 + 关键字段
- 边：表之间的关系（1:1, 1:N, N:M）
- 边标签：关系类型
```
