---
name: "Suparagent"
genre: "agent-framework"
url: "https://github.com/Anil-matcha/suparagent"
repo: "Anil-matcha/suparagent"
license: "Apache-2.0"
stars: 7312
language: "Python"
created: "2023-05-25"
updated: "2026-12-11"
forks: 967
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9322
archived: false
flags: ["unverified"]
risk_notes: "READMEは本プロジェクトを開発中とし、デスクトップリリースやセルフホスト等は実験的で進化中と説明しています。インストーラーは実験的かつ未署名で、リリース間の更新経路はエンドツーエンドで未検証です。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RealMarvelX/status/2121488401471852564"]
fetched_at: "2026-12-13T22:24:38.620807+00:00"
---

# Suparagent

## 出来ること

- 公式READMEによると、名前・役割・エンジン・ワークスペース・メモリー・承認設定を持つエージェントを作成できます。リード役が専門エージェントに作業を委任したり、共有ルームで調整したりできます。会話やメモリーの検索、定期・Webhook・手動実行のルーティン、承認付きのツール利用なども説明されています。利用可能な機能はエンジンによって異なります。

## 目的・背景

- READMEはSuparagentを、エージェント、会話、メモリー、ルーティン、承認をまとめて扱うAIワークスペースと説明しています。デスクトップアプリまたはセルフホストサーバーとして利用でき、ホスト型サービスは別製品です。モデルやモデル契約は同梱されず、利用者がエンジンとプロバイダーアカウントを用意します。

## 依存関係

- デスクトップのクイックスタートにはNode.js 22以降、uv、同じコンピューター上で利用できるエンジンが必要です。エンジンのCLI利用時は事前のインストールとサインインが必要です。Dockerは隔離されたエージェントコンピューターを使う場合のみ必要とされています。

## 実行条件

- READMEのデスクトップ手順はソースチェックアウトから実行します。セルフホストはLinuxサーバー、HTTPS、DockerまたはNode.jsとuv、エンジンを必要条件として挙げています。デスクトップとセルフホストはいずれも実験的と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：
1. `git clone https://github.com/Anil-matcha/suparagent.git`
2. `cd suparagent/desktop`
3. `npm run app`
4. 初回起動時にエンジン、ワークスペース、承認モードを選ぶ。
5. Settings → Enginesでエンジンの準備状態を確認し、名前・役割・ワークスペースを指定してエージェントを作成する。
6. チャットを開始する。READMEは、操作に承認が必要な場合に一時停止する設定として「Ask first」を案内しています。

この掲載はREADME記載手順の紹介で、実際の実行や再現性は確認していません。

## 変更履歴

- 2026-12-13: 初回登録
