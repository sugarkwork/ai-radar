---
name: "ARTEX"
genre: "agent-framework"
url: "https://github.com/BaaRai/ARTEX"
repo: "BaaRai/ARTEX"
license: "AGPL-3.0"
stars: 33302
language: "Go"
created: "2026-10-08"
updated: "2026-12-06"
forks: 11983
open_issues: 104
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22357
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるCookie/Tokenの同期、反射シェルによる再検証、並行スキャンの速度は、添付READMEの範囲では確認できない。機能としての記載と独立した動作確認は区別すること。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/mingzi206/status/2120823862481043478"]
fetched_at: "2026-12-06T18:41:12.579062+00:00"
---

# ARTEX

## 出来ること

- 公式READMEは、プランナーが目標を分解し、ワーカーが実ツールを実行するセルフホスト型のLLM駆動侵入テスト基盤と説明している。資産グラフとタスクごとの探索グラフを連携させ、発見事項に根拠となるHTTPリクエストとレスポンスを関連付ける設計。スコープ制御、承認ゲート、予算制御も記載されている。これらはREADME上の説明であり、独立した実測ではない。

## 目的・背景

- READMEによれば、プランナー・ワーカーによる自律的な探索と、資産・試行・根拠の追跡を組み合わせて侵入テストを進める。投稿者はログイン状態の活用や再検証ノードなどを紹介しているが、添付READMEから確認できない細部は未確認。

## 依存関係

- READMEのQuick startはDocker Composeを使用し、PostgreSQL、ARTEXパネル、runnerを起動する構成。ワーカーとegress proxyのイメージはタスクごとにDocker socketから起動されると説明されている。モデル接続先はAnthropic/OpenAI互換エンドポイントまたはローカルOllamaと記載。

## 実行条件

- READMEのQuick start手順は、リポジトリをcloneし、.env.exampleを.envにコピーしてPOSTGRES_PASSWORDとARTEX_RUNNER_TOKENを設定し、指定されたDocker Composeのbuildと起動コマンドを実行するもの。LLMキーは任意とされる。Docker Desktop for Windows/macOSでは分離テストのためdesktop overlayを使うようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `git clone https://github.com/BaaRai/ARTEX.git` 2) `cd ARTEX` 3) `.env.example`を`.env`へコピーし、`POSTGRES_PASSWORD`と`ARTEX_RUNNER_TOKEN`を設定 4) `docker compose build artex artex-runner` 5) `docker compose --profile build-only build artex-worker artex-egress-proxy` 6) `docker compose up -d`。初回アクセス時は起動ログに表示されるsetup tokenを使う。Docker DesktopではREADME記載のoverlayを追加して起動する。実用・再現性は未確認。

## 変更履歴

- 2026-12-06: 初回登録
