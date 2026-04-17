---
name: process-designer
description: 设计业务流程，输出流程架构图和关键流程泳道图。
context: fork
permissions:
  - read: 读取session.md、读取需求分析文档、读取功能架构文档
  - write: 创建业务流程文档、更新session.md
  - file_system: 访问设计文件夹、创建文件
  - obsidian: 使用Obsidian展示输出
  - json-canvas: 使用json-canvas绘制泳道图和流程架构图
---


# 流程设计指南（AI执行版）

## 前置条件（MUST READ）
- MUST: 从 session.md 读取当前阶段和模块信息
- MUST: 从设计文件夹读取需求分析文档（01-需求分析.md）
- MUST: 从设计文件夹读取功能架构设计结果（02-功能架构.md）

## 输出类型（MUST PRODUCE）
- **流程架构图**：展示整体流程框架和关键流程节点
- **关键流程泳道图**：展示具体流程的详细步骤和责任分工

## 输出工具（MUST USE）
所有输出必须使用Obsidian展示，泳道图必须使用json-canvas skill创建。

## 设计方法（MUST FOLLOW）
### 流程架构设计：
1. MUST: 基于功能模块直接输出流程架构
2. MUST: 在流程架构中定义关键流程节点和流转关系
3. MUST: 识别并定义关键业务流程
4. MUST: 必须使用json-canvas skill绘制关键流程的泳道图

## 输出格式（MUST USE）
- **流程架构图**：展示整体流程框架和关键流程节点
- **关键流程泳道图**：必须使用json-canvas skill创建Canvas文件，展示具体流程的详细步骤和责任分工

## JSON Canvas调用脚本（MUST USE）
```
# 创建泳道图
使用 json-canvas skill 创建以下结构：
- 泳道：每个角色一个泳道
- 节点：流程步骤
- 边：流程流转方向
```
