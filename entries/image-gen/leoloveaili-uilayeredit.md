---
name: "UILayerEdit — Game UI Studio"
genre: "image-gen"
url: "https://github.com/leoloveaili/UILayerEdit"
repo: "leoloveaili/UILayerEdit"
license: "Apache-2.0"
stars: 40
language: "Python"
created: "2026-12-01"
updated: "2026-12-02"
forks: 13
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 10002
archived: false
flags: ["unverified"]
risk_notes: "実際のモデル利用時は、視覚モデル・参考画像からの画像生成モデル・LLMの設定と呼び出し枠が必要。READMEには具体的なモデル名、料金、利用上限の詳細がない。Unityインポーターや生成物の実機での再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132626693433208928"]
fetched_at: "2026-12-26T12:42:12.247061+00:00"
---

# UILayerEdit — Game UI Studio

## 出来ること

- READMEによると、画像を解析して分割候補・レイヤー位置・分割ヒントを提示し、選択した範囲の素材を分割できる。素材の再生成や置換、再構成プレビューを経て、透明PNG・Manifest・Unity ZIPをバージョン単位でダウンロードし、同梱インポーターで編集可能なUGUI Prefabを生成する。外部Agent向けHTTP APIも案内されている。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- 高精細なゲームUI画像を、再利用可能なアート素材とUnity UGUI用の編集可能な素材へ整理するためのWebワークベンチとして説明されている。READMEはPPT画像も入力例として挙げている。

## 依存関係

- フルSaaS起動にはDocker Compose、Node.js、pnpmが必要。READMEはPostgreSQLと共有制作用ボリュームを既定構成として記載し、モデル利用時には視覚モデル、参考画像からの画像生成モデル、LLMを設定すると説明している。

## 実行条件

- READMEの起動例はPowerShell向け。`.env.example`を`.env.m2.local`へコピーし、データベースと初期管理者のパスワードを設定してから、フロントエンド依存関係のインストール・ビルドとDocker Composeのproduction profile起動を行う。初期管理者パスワードは12〜256文字。既定のデプロイはローカルアクセス向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env.example`を`.env.m2.local`へコピーし、ランダムなDBパスワードと初期管理者パスワードを設定。2. `pnpm -C frontend install --frozen-lockfile`、`pnpm -C frontend run build`を実行。3. `docker compose --env-file .env.m2.local --profile production up -d --build`で起動。4. UI画像をアップロードし、分割候補を確認して分割、プレビュー後にPNG・Manifest・Unity ZIPを取得する。Unityでは同梱インポーターでUGUI Prefabを生成する。

## 変更履歴

- 2026-12-26: 初回登録
