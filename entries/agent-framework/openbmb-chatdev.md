---
name: "ChatDev 2.0 (DevAll)"
genre: "agent-framework"
url: "https://github.com/OpenBMB/ChatDev"
flags: ["unverified"]
risk_notes: "提供されたREADME本文は実行手順の途中で終わっているため、ChatDev 2.0の起動方法は確認できていない。"
repo: "OpenBMB/ChatDev"
stars: 35013
forks: 4378
open_issues: 139
size_kb: 391601
language: "Python"
created: "2023-08-28"
updated: "2026-11-06"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136937849090200040"]
fetched_at: "2026-12-27T03:32:13.175466+00:00"
---

# ChatDev 2.0 (DevAll)

## 出来ること

- READMEによると、ChatDev 2.0 (DevAll) は、設定を通じてカスタムのマルチエージェントシステムを構築・実行するゼロコードのオーケストレーションプラットフォーム。データ可視化、3D生成、深層調査などのシナリオを例に挙げている。これらはREADMEに記載された用途であり、個別の出力品質や実用性は確認していない。

## 目的・背景

- READMEは、ChatDevがソフトウェア開発向けのマルチエージェントシステムから、より広い用途を想定するオーケストレーションプラットフォームへ発展したと説明している。従来版のChatDev 1.0は別ブランチのLegacy版として案内されている。

## 依存関係

- READMEのQuick Startでは、Python依存関係の管理にuv、フロントエンドにNode.jsとnpmを使用する。

## 実行条件

- README記載の前提条件はmacOS、Linux、WSLまたはWindows、Python 3.12以上、Node.js 18以上、uv。LLMプロバイダー用に.envへAPI_KEYとBASE_URLを設定する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順は、リポジトリのルートで `uv sync` を実行し、`cd frontend && npm install` でフロントエンド依存関係を入れる。次に `.env.example` を `.env` にコピーし、利用するLLMプロバイダーの `API_KEY` と `BASE_URL` を設定する。提供された本文では、その後のChatDev 2.0起動手順を確認できない。

## 変更履歴

- 2026-12-27: 初回登録
