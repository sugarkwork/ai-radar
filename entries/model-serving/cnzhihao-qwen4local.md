---
name: "Qwen4Local"
genre: "model-serving"
url: "https://github.com/cnzhihao/Qwen4Local"
repo: "cnzhihao/Qwen4Local"
license: "MIT"
stars: 34
language: "Swift"
created: "2026-12-05"
updated: "2026-12-05"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 153
archived: false
flags: ["unverified"]
risk_notes: "元投稿の抜粋は複数の別セットアップの性能値を紹介しており、このリポジトリでの性能を裏付けない。README記載の機能・手順は作者の説明で、独立実測ではない。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:37:22.028899+00:00"
---

# Qwen4Local

## 出来ること

- READMEによると、Apple Silicon MacにQwen4-35B-A3B-GGUFを展開し、OpenAI互換APIを提供するmacOSメニューバーアプリ。ハードウェアに応じた量子化版の推奨、ModelScopeミラーからのダウンロード、主・子サービスの起動、コンテキスト長などの設定に対応すると作者は説明している。

## 目的・背景

- Qwen4モデルをローカルで動かし、OpenAI互換クライアントから利用するためのアプリとしてREADMEに記載されている。

## 依存関係

- README記載の推論エンジンはllama.cpp。初回デプロイ時にModelScopeツールを自動準備する。ソースからのビルドにはXcode Command Line Toolsのswiftcが必要。

## 実行条件

- README記載の要件はApple Silicon（Mシリーズ）、ユニファイドメモリ24GB以上（48GB以上を推奨）、モデル用の空きディスク容量40GB以上。ソースビルドの依存条件はmacOS 13以降とXcode Command Line Tools。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: アプリを開いてハードウェア検出と量子化版の推奨を受け、「ダウンロード并部署」を選ぶ。初回はllama.cppとModelScopeツールの準備およびモデルのダウンロードが行われる。完了後、Base URL、API Key、モデルIDをOpenAI互換クライアントに設定する。

## 変更履歴

- 2026-12-09: 初回登録
