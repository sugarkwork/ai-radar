---
name: "Astra"
genre: "coding-agent"
url: "https://github.com/Echoxiawan/Astra"
repo: "Echoxiawan/Astra"
license: "Apache-2.0"
stars: 294
language: "Python"
created: "2026-11-18"
updated: "2026-12-23"
forks: 26
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 4551
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132453764292620614"]
fetched_at: "2026-12-26T16:44:25.939164+00:00"
---

# Astra

## 出来ること

- 公式READMEによると、自然言語でテストの前提条件・操作・検証を記述し、AIとAppium 2でAndroid/iOSの実機およびHybrid H5、PlaywrightでWeb UIのテストを実行できます。READMEでは、成功した手動の単一ケース実行からpytest用のAppiumまたはPlaywrightスクリプトを生成し、以降のスクリプト実行はAIを使わないと説明されています。

## 目的・背景

- READMEは、AIによる初回のテスト実行とスクリプト生成、その後の反復回帰テストを分ける構成を説明しています。生成スクリプトは独立して実行できるものとしてREADMEに記載されています。

## 依存関係

- README記載の主な前提は、MySQL 8.x、Redis 6.x、OpenAI互換のマルチモーダルモデルエンドポイント、Docker EngineとDocker Compose v2です。実機テストにはAppium 2とUiAutomator2またはXCUITestが必要です。Web UIテストにはPlaywright Serverが使われます。スクリーンショット等の保存先としてAlibaba Cloud OSS、または開発・デモ向けのローカル保存設定が記載されています。

## 実行条件

- README記載のDocker手順は、リポジトリを取得し、backend/.env.exampleから設定ファイルを作成してMySQL、Redis、AI、OSSまたはローカル保存の設定を行い、docker compose up -d --buildを実行する流れです。実機を接続するホストではAppiumとdevice agentも別途起動します。READMEは本番ログインにLDAPを挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker手順: `git clone https://github.com/Echoxiawan/Astra.git`、`cd Astra`、`cp backend/.env.example backend/.env`、必要な接続設定を記入し、`docker compose up -d --build`。既存DBの更新時は`docker compose exec backend alembic upgrade head`を実行します。実機テストでは、別途デバイスホスト上でAppiumとdevice agentを起動して接続します。

## 変更履歴

- 2026-12-26: 初回登録
