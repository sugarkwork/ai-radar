---
name: "CodeSculpt"
genre: "3d-motion"
url: "https://github.com/AmChuri/codesculpt"
repo: "AmChuri/codesculpt"
flags: ["unverified"]
risk_notes: "性能比較と印刷検証は作者の報告。独立した実測は未確認。MCP・Claude Code・Codexとの連携は添付READMEでは確認できない。"
stars: 4
forks: 1
open_issues: 0
size_kb: 42094
language: "Rust"
created: "2026-12-11"
updated: "2026-12-19"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/CY160909/status/2133929936037503306"]
fetched_at: "2026-12-23T10:29:25.243435+00:00"
---

# CodeSculpt

## 出来ること

- CodeSculpt-Pipeで形状を記述し、STL、3MF、Bambu用3MF、GLB、STEP、HTMLビューアー、レンダリング画像を出力できるとREADMEは説明する。色やグループを指定できる。作者は多色モデルのOrcaSlicerでのスライス結果を報告している。

## 目的・背景

- LLMエージェントや制作者が短いスクリプトで3D形状を作り、検査結果をテキストで受け取るためのCLI。Scultaのフォークで、作者によれば造形向け機能を追加している。

## 依存関係

- READMEはBlenderやGPUを不要としている。CLI以外の必須依存関係は添付範囲では不明。

## 実行条件

- CLIとして実行する。READMEにはApple Silicon Macでの作者による測定例がある。対応OSの全範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例ではunits("mm")で単位を指定し、plaqueで台、text3dで文字を作り、move、color、groupで配置と色を設定する。codesculpt eval --strict --terse --scene に --out tag.bambu.3mf や --out tag.html を指定して出力する。

## 変更履歴

- 2026-12-23: 初回登録
