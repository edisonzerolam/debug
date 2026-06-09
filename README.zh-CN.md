# debug 智能体调试（中文版）

日志追踪、崩溃分析、内存泄漏检测和 HTTP 调试。提供结构化诊断脚本和 Windows 专属调试知识库。

🌐 **语言**: [English](README.md) | **简体中文**（当前）

## 描述

为 OpenClaw 框架提供系统化调试能力。

### 核心特性

- **日志追踪**：跨多文件的日志聚合分析
- **崩溃分析**：从栈跟踪定位根因
- **内存泄漏检测**：Python/Node.js 内存分析脚本
- **HTTP 调试**：请求/响应/性能分析
- **Windows 专属知识库**：处理 Windows 特有调试场景
- **结构化诊断**：先重现场景，再隔离变量

### 适用场景

- 生产环境故障排查
- 应用崩溃分析
- 性能问题诊断
- HTTP API 调试

## 安装

将整个 debug/ 目录复制到 OpenClaw 技能目录（通常是 ~/.openclaw-skills/debug/）。

## 目录结构

\debug/
├── SKILL.md          # 技能主定义（先读这个）
├── references/       # 参考文档
├── scripts/          # 可执行工具
├── _knowledge/       # 知识库
└── _meta.json        # 技能元数据
\
## 许可证

MIT — 详见 [LICENSE](LICENSE)

---

## 🙋 致中国用户

本仓库同时提供英文和简体中文文档。如果你发现任何翻译问题，欢迎提 Issue 或 PR。
