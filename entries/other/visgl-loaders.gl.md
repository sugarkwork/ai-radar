---
name: "loaders.gl"
genre: "other"
url: "https://github.com/visgl/loaders.gl"
repo: "visgl/loaders.gl"
license: "unknown"
stars: 863
language: "TypeScript"
created: "2018-09-07"
updated: "2026-12-02"
forks: 231
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 639647
archived: false
flags: ["unverified"]
risk_notes: "GitHub API 的 license 字段为 unknown；README 声明项目使用 MIT 许可，并提示部分模块及数据内容有各自的许可条款。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120456509494604107"]
fetched_at: "2026-12-02T12:15:52.275331+00:00"
---

# loaders.gl

## 出来ること

- 为可视化应用加载和写入多种数据格式。README列出的模块涵盖地理空间、3D、影像、点云、表格、科学数据、地图瓦片和追踪数据等；具体格式、编码及协议见各模块文档。

## 目的・背景

- 项目定位为框架无关的加载器与写入器集合，面向可视化中的地理空间、3D及大型数据处理，属于 vis.gl。

## 依存関係

- README提供 Yarn workspace 工作流：运行 yarn install 安装工作区依赖。部分格式的可用性取决于运行环境和可选编解码器；具体依赖及限制需查对应模块文档。

## 実行条件

- README指向开发环境指南以了解运行时要求和浏览器设置。列出的工作流包括构建模块及 worker bundle、Node.js 与 Chromium 测试，以及网站构建。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 开发工作流：运行 yarn install 安装依赖；运行 yarn build 构建模块，再运行 yarn build-workers 生成 worker bundle。

## 変更履歴

- 2026-12-04: 初回登録
