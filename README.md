> **中文** | [English](README_en.md)

<div align="center">

# 面霸

**智能面试刷题助手**

[立即体验](https://mianba.xiaojiu.pw) · [报告问题](https://github.com/wjyxiaojiu-del/mianba/issues)

![Version](https://img.shields.io/badge/version-1.0.0-cc785c?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)
![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?style=flat-square&logo=typescript)

</div>

---

## 简介

面霸是一款智能面试刷题工具，题库、进度、AI 对话全部存储在浏览器本地，无需注册、无需服务器，打开即用。

**核心理念：** 不只是背题，而是真正理解——通过 AI 教练辅助、进度追踪和薄弱点分析，帮助你在面试中清晰表达。

---

## 功能特性

### 题库管理

- 内置前端高频面试题，覆盖 JS 基础、React、CSS、网络、手写题等模块
- 支持导入自定义 JSON 题库，也可通过 AI 出题 Prompt 批量生成
- 三级难度标注（初级 / 中级 / 高级），支持按模块、难度、状态筛选

### 智能刷题

- 学习状态追踪：未学习 / 待复习 / 已掌握
- 连刷记录：每日作答计数、连击天数、历史最高记录
- 专项练习：自由组合模块 × 难度 × 状态，支持随机顺序

### AI 面试教练

- 接入任意兼容 OpenAI API 的模型（默认接入 Mimo V2.5 Pro）
- 快捷动作：分析考点 / 答题结构 / 优化答案 / 追问预测 / 踩坑提醒 / 模拟面试
- AI 助手支持 `A` 快捷键呼出、单题会话清空、回答复制和重试
- 流式输出，支持自定义 System Prompt

### 数据与进度

- 模块进度环形图 + 分项进度条，一眼看清短板
- 薄弱点分析：按复习频次聚合，聚焦最需强化的知识点
- 题目笔记：每题可记录理解、易错点和面试表达，支持 Markdown 预览
- 数据全量导出 / 导入（JSON 备份）
- 所有数据存储在浏览器 IndexedDB，完全离线可用
- 支持 PWA 安装

---

## 快速开始

```bash
git clone https://github.com/wjyxiaojiu-del/mianba.git
cd mianba
npm install
npm run dev
```

访问 [http://localhost:5173](http://localhost:5173)

### 构建部署

```bash
npm run build
# dist/ 目录即为静态产物，可部署到任意静态服务器
```

---

## 技术栈

| 类别     | 技术                              |
| -------- | --------------------------------- |
| 框架     | React 19 + TypeScript 5.9         |
| 构建     | Vite 7 + Tailwind CSS v4          |
| 路由     | React Router v7                   |
| 存储     | IndexedDB（idb）+ localStorage    |
| Markdown | react-markdown + rehype-highlight |
| PWA      | vite-plugin-pwa                    |
| 代码规范 | Biome                             |

---

## License

[MIT](LICENSE)
