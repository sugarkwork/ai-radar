---
name: "Odysseus"
genre: "agent-framework"
url: "https://github.com/odysseus-dev/odysseus"
repo: "odysseus-dev/odysseus"
license: "AGPL-3.0"
stars: 97245
language: "Python"
created: "2026-05-31"
updated: "2027-01-01"
forks: 2237
open_issues: 1759
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 72852
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるQwen 3.5を基にした微調整、GAIA等のスコア、モデル容量、Routerが選ぶツール数、Windows/macOSでのサンドボックス挙動は添付READMEでは確認できません。READMEはAjaxの対応版・ハードウェア要件・起動手順の詳細をsetup guideへ案内していますが、その資料は今回の確認対象に含まれていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yupengfei990919/status/2138879548355666046"]
fetched_at: "2027-01-01T07:30:53.618819+00:00"
---

# Odysseus

## 出来ること

- 公式READMEによると、チャットとエージェント、Web閲覧・調査、文書編集、写真編集、メール、ノート、カレンダー等を備えるセルフホスト型AIワークスペースです。ローカルまたはAPI経由のモデルを利用できます。READMEはOdysseus向けにファインチューニングした9BモデルAjaxを紹介し、検索、ファイル読み取り、ツール利用向けと説明しています。

## 目的・背景

- 自分のハードウェア上でAIワークスペースとモデルを動かす用途がREADMEに記載されています。AjaxについてはNVIDIA GPU、Apple Silicon、llama.cpp向けの版があると説明されています。投稿にあるベンチマーク数値や微調整元モデルはREADMEで確認できません。

## 依存関係

- READMEのQuick StartではDockerが必要とされ、Docker Composeで起動します。ネイティブインストールやOS別の条件はsetup guideを参照するよう案内されています。

## 実行条件

- READMEが示すQuick Startは、リポジトリをcloneし、`.env.example`を`.env`にコピーしてから`docker compose up -d --build`を実行する手順です。Ajaxの具体的なハードウェア要件や各版の条件は、READMEが案内するsetup guide本文を今回確認していないため不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startに従い、`git clone -b main https://github.com/odysseus-dev/odysseus.git`、`cd odysseus`、`cp .env.example .env`、`docker compose up -d --build`の順に実行します。コンテナ起動後にアカウントを作成します。

## 変更履歴

- 2027-01-01: 初回登録
