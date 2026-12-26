---
name: "apfel"
genre: "model-serving"
url: "https://github.com/Arthur-Ficial/apfel"
repo: "Arthur-Ficial/apfel"
license: "MIT"
stars: 6681
language: "Swift"
created: "2026-03-24"
updated: "2026-12-13"
forks: 256
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 88
size_kb: 8502
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はmacOS 27で8Kコンテキストと述べるが、READMEでは8192トークン窓の条件をmacOS 27、M3以降、12GB以上としている。M1/M2およびmacOS 26は4096トークン。 投稿はmacOS 27で8Kコンテキストと述べていますが、READMEによると8192トークン窓はmacOS 27かつM3以降・メモリ12GB以上の場合です。M1/M2およびmacOS 26では4096トークンです。約3Bというモデル規模と、投稿記載の localhost:11434/v1 という具体的なエンドポイントは、提示されたREADME本文では確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/BlockInsight214/status/2124375069610897728"]
fetched_at: "2026-12-26T20:38:27.305300+00:00"
---

# apfel

## 出来ること

- Apple Foundation ModelsをUNIXコマンドとローカルのOpenAI互換サーバーとして利用できる。READMEには、MCPツール呼び出し、ファイル入力、PDF・画像のテキスト抽出とOCR、JSON出力およびスキーマ指定出力が記載されている。推論はオンデバイスで行うとREADMEが説明している。

## 目的・背景

- Macに搭載されたApple Foundation Modelsを、APIキーやクラウドを使わずローカルから利用できるようにするプロジェクト。

## 依存関係

- Apple Foundation Modelsを使用。READMEの要件はApple Silicon（M1以降）、macOS 26 Tahoe以降、Apple Intelligence有効。ソースからビルドする場合はmacOS 27 SDKを含むCommand Line ToolsとSwift 6.3が必要と記載されている。

## 実行条件

- README記載の実行要件はApple Silicon（M1以降）、macOS 26 Tahoe以降、Apple Intelligence有効。macOS 27でM3以降かつメモリ12GB以上の場合は8192トークン窓、それ以外のM1/M2およびmacOS 26では4096トークンとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install apfel` を実行し、CLIは `apfel "prompt"`、ローカルサーバーは `apfel --serve` で起動する。READMEには `--mcp` を使ったMCPサーバー接続例もある。

## 変更履歴

- 2026-12-26: 初回登録
