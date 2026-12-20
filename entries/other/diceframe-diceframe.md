---
name: "DiceFrame"
genre: "other"
url: "https://github.com/diceframe/diceframe"
repo: "diceframe/diceframe"
stars: 201
forks: 38
open_issues: 23
size_kb: 114622
language: "Python"
created: "2026-07-15"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/dextune/status/2122162490469491003"]
fetched_at: "2026-12-20T14:10:04.740905+00:00"
---

# DiceFrame

## 出来ること

- 公式READMEは、D&D・CoC・独自ルールに対応するセルフホスト型AI卓上RPGエンジンと説明しています。ブラウザーでのソロ・複数人プレイ、自然言語による行動入力、自動判定とキャラクター状態管理、ワールドやルール等の作成、スクリプト・PDF・対応モジュールの取り込み、AIによる作成支援、キャンペーン要約、任意の記憶呼び出し、音声合成、プラグインとチャットボットに対応するとREADMEに記載されています。プレイ例GIFは「scripted check results and GM replies（判定結果とGM応答をスクリプトで設定したデモ）」と明記されています。

## 目的・背景

- READMEでは、友人との共有プレイを含む卓上RPGをブラウザーで進行し、ルールに沿った判定や長期キャンペーンの管理を支援するエンジンとして紹介されています。これらはREADMEの説明であり、独立した実機評価ではありません。

## 依存関係

- ソースから実行する場合、README記載の要件はPython 3.10以上、Node.js 20.19以上または22.12以上、OpenAI互換のChat Completionsエンドポイントです。Windowsポータブル版とDocker版について、READMEのクイックスタートにはこの個別要件の記載はありません。

## 実行条件

- READMEのソース実行手順は、リポジトリをcloneし、frontend-v2で `npm ci && npm run build` を実行、ルートで `pip install -r requirements.txt` を実行後、`python web_server.py` を起動する流れです。Windows版はReleasesからインストーラーまたはportable ZIPを取得し、portable版は展開して `DiceFrame.exe` を実行します。Docker版はリポジトリまたはソースリリース内で `.env.example` を `.env` にコピーして必要に応じて編集し、`docker compose pull`、`docker compose up -d` を実行します。起動後に設定画面でプロバイダーとモデルを設定する手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは公式ReleasesからWindowsインストーラーまたはportable ZIPを取得します。ソース版では `git clone https://github.com/diceframe/diceframe.git` の後、README記載のNode.jsビルド、Python依存関係インストール、`python web_server.py` の順に実行します。Docker版では `.env` を準備して `docker compose pull` と `docker compose up -d` を実行します。詳しい手順はREADMEからリンクされたインストール文書を参照してください。

## 変更履歴

- 2026-12-20: 初回登録
