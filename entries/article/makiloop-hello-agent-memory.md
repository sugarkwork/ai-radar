---
name: "Agent 记忆系统图解学习指南"
genre: "article"
url: "https://github.com/MakiLoop/hello-agent-memory"
repo: "MakiLoop/hello-agent-memory"
license: "unknown"
stars: 24
language: "Python"
created: "2026-12-08"
updated: "2026-12-11"
forks: 6
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 36082
archived: false
flags: ["unverified"]
risk_notes: "仓库未标注明确开源许可证；商用复用权限不明。实验的实际运行与复现情况未独立验证。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/DavidAlexlvw/status/2131290638373257672"]
fetched_at: "2026-12-12T09:37:47.007013+00:00"
---

# Agent 记忆系统图解学习指南

## 出来ること

- 以认知科学与工程实践为主线介绍 Agent Memory：梳理工作记忆、情景记忆、语义记忆、程序性记忆，以及记忆系统的写入器、存储与索引、管理器、检索器四个组件和输入、维护、输出三条数据流。还讨论 RAG 与 Agent Memory 的关系、代表性系统设计、评测基准和设计原则。仓库列有五个配套实验，涵盖上下文管理、记忆系统搭建、时间感知事实、文件式记忆和小型评测。

## 目的・背景

- 作者称该指南由其在 LINUX DO 发布的两篇文章整理而成，并补充了配套实验，旨在系统梳理 Agent Memory 的概念、方法与工程设计。

## 依存関係

- 实验说明称实验只使用 Python 标准库；未配置模型时回放仓库录制的模型回复，配置 OpenAI 兼容接口的地址、密钥和模型名后可实时调用模型。

## 実行条件

- 实验运行要求 Python 3.10 及以上。实时调用模型需在 labs/.env 配置兼容接口地址、密钥和模型名；未配置时以录制的模型回复演示。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 阅读可从仓库提供的在线指南或 PDF 开始。进行配套实验时，按实验总说明查看配置与验收条件；要求 Python 3.10 及以上。无需实时模型调用的演示使用仓库录制的模型回复。

## 変更履歴

- 2026-12-12: 初回登録
