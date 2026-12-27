---
name: "Vellum Studio"
genre: "video-gen"
url: "https://github.com/kylesean/vellum-studio"
repo: "kylesean/vellum-studio"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-12-02"
updated: "2026-12-03"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 39852
archived: false
flags: ["unverified"]
risk_notes: "READMEの字幕キューは en/zh の2言語フィールドで、第三言語には DualSubtitleBar の編集が必要と記載。投稿文の効果説明は独立検証されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131343265018286106"]
fetched_at: "2026-12-27T17:49:31.567875+00:00"
---

# Vellum Studio

## 出来ること

- 縦型のビジュアルエッセイを制作するエンジン。READMEによると、TypeScript中心のCLI、編集イラスト向けのカバー生成、適応型ビジュアルQC、ヘッドレスMCPサーバーを備える。題材とストーリーボードから、タイポグラフィや限定的なアニメーションを含む映像を構成できる。

## 目的・背景

- 特定のAIエージェント基盤や画像・動画APIから、決定的なレンダリング、タイポグラフィ、地図、音声マスタリング、アルファマット処理を切り離すことを目的とする。READMEは、人・スクリプト・エージェントのいずれが駆動しても同じエピソードを同じようにレンダリングできると説明している。

## 依存関係

- READMEの構成説明では、レンダリングやCLI等の中核はTypeScriptで、音声、地図、アルファマット等の処理にPythonコンパイラ群を分離している。具体的な依存パッケージの全体は、提示されたREADME抜粋から確認できない。

## 実行条件

- README記載の標準出力は9:16、1440×2560、60fps。CLIは `pnpm vellum` として案内され、例として `pnpm vellum preview <slug>` が示されている。Node.js等の必要バージョンは提示されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、同梱エピソードを `pnpm vellum preview <slug>` でプレビューできる。`<slug>` には `candidate` または `sugar` を指定する。

## 変更履歴

- 2026-12-27: 初回登録
