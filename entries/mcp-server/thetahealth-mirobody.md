---
name: "Mirobody"
genre: "mcp-server"
url: "https://github.com/thetahealth/mirobody"
repo: "thetahealth/mirobody"
flags: ["unverified"]
risk_notes: "投稿にある生成時間・件数とuvxでの実行結果は添付READMEでは確認できない。クラウドモデルを使う構成では文書をクラウドモデルが読み取る。"
stars: 2025
forks: 311
open_issues: 15
size_kb: 116268
language: "Python"
created: "2025-11-29"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cgnot996/status/2123572429478146347"]
fetched_at: "2026-12-25T07:48:41.370465+00:00"
---

# Mirobody

## 出来ること

- 検査報告のPDF・写真・表計算ファイルを履歴にまとめ、各数値から元のページを参照できる。名称と単位を共通化し、推移を表示する。Apple HealthのエクスポートやGarmin、Oura、Whoopとの連携、家族の記録の共有権限管理、MCP経由でのClaude Code・Codex・Cursor接続もREADMEに記載されている。診断や処方は行わない。

## 目的・背景

- 異なる出典の健康データを共通の名称・単位で整理し、数値の出典をたどれる記録をAIエージェントから利用するための仕組み。

## 依存関係

- Docker Composeを使う構成では、画像を読み取れるモデルのAPIキーを用意する。完全ローカル構成ではllama.cppと回答用・文書読取用の2モデルを使用する。初回起動時にコンテナイメージとモデルの重みを取得する。

## 実行条件

- WindowsではWSL 2の端末を使用する。CPUローカル構成のREADME推奨はメモリ16 GB、うちDockerに8 GB以上。GPUは不要とされる。CPUでは回答に数分かかる場合がある。実データ投入前には本番サーバー設定を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker Composeを用意し、リポジトリを取得して起動する。
```bash
git clone --depth 1 https://github.com/thetahealth/mirobody.git && cd mirobody
./deploy.sh
```
表示された設定リンクでモデルAPIキーを入力する。README記載のデモアカウントでログインし、サンプル報告をDataページにアップロードする。完全ローカルCPU構成では起動コマンドを `COMPOSE_PROFILES=local-cpu ./deploy.sh` にする。

## 変更履歴

- 2026-12-25: 初回登録
