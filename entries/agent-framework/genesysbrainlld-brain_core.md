---
name: "GenesysBrain"
genre: "agent-framework"
url: "https://github.com/GenesysBrainLLD/brain_core"
repo: "GenesysBrainLLD/brain_core"
license: "unknown"
stars: 71
language: "TypeScript"
created: "2026-12-21"
updated: "2026-12-23"
forks: 0
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 20109
archived: false
flags: ["unverified"]
risk_notes: "ライセンス欄は取得データ上 unknown です。READMEは brain_core License としていますが、ライセンス本文は今回の資料に含まれていないため、条件は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TheArthiAI/status/2135718824410566925"]
fetched_at: "2026-12-24T04:18:39.908598+00:00"
---

# GenesysBrain

## 出来ること

- READMEによると、writerがSpaceへ送ったテキストをmaskerが先に読み、検出した名前や個人情報をタグに置き換えます。coreはマスク済みテキストから検索用passage、モデルが回答を作るための情報、テキストに記された型付きレコードを構成します。エージェントは型付き書き込みと変更feedを通じてメモリを共有し、chatではモデルが話者の発言を記憶する会話を行います。CLI `gb`、TypeScript・Python SDK、2つのMCPサーバーから利用できます。これらの機能説明はREADMEに記載されたもので、独立した動作確認はしていません。

## 目的・背景

- READMEは、エージェントと人が共有するメモリを提供するプロジェクトと説明しています。

## 依存関係

- READMEでは、Postgresとpgvectorを使い、identityにはOpenID Connectを使うと説明しています。モデルプロバイダーとしてOpenAI APIまたはOpenAI互換gatewayを呼び出す構成です。

## 実行条件

- READMEには、個人利用・評価向けのMacローカルインストールと、組織向けのNVIDIA GPU搭載Linuxホストへのデプロイ手順への案内があります。インストールでは利用者自身のAPIキーを使ってモデルプロバイダーを呼び出します。Macでモデル設定なしに起動した場合は canned answer を返すモデルのdoubleで動作し、文書に基づく回答を求めるchat turnは `answer_unavailable` で拒否されるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する `docs/guide/start-here.md` は、空のマシンから最初の回答までの手順です。インストール先に応じて、Mac向けの `docs/guide/install-mac.md` またはLinux/NVIDIA GPU向けの `deploy/README.md` を参照してください。

## 変更履歴

- 2026-12-24: 初回登録
