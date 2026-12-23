---
name: "human-muscle-rig"
genre: "3d-motion"
url: "https://github.com/robin38n/human-muscle-rig"
repo: "robin38n/human-muscle-rig"
license: "MIT"
stars: 29
forks: 3
open_issues: 0
size_kb: 13812
language: "Python"
created: "2026-11-27"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/thegreatest_sv/status/2135450765812752518"]
fetched_at: "2026-12-23T06:22:11.649669+00:00"
---

# human-muscle-rig

## 出来ること

- READMEによると、筋肉・骨・腱・筋膜など347個の構造と126関節を持つ人体モデル。関節角度でポーズを設定でき、構造のハイライト、筋肉の活動役割の色分け、ポーズによる筋肉の伸張表示、X線表示に対応する。GLBとUSDZ形式があり、ブラウザーで動かせるビューアも案内されている。運動やルーティン自体はモデルではなく、それを利用するアプリ側の機能。

## 目的・背景

- BodyParts3Dの解剖データベースからスクリプトで構築する、リギング可能な人体モデルとして説明されている。

## 依存関係

- README記載のビルド環境はuv、Node 22.12以上、pnpm。RealityKitのチェックにはmacOSとXcodeが必要で、それ以外の環境ではスキップされる。

## 実行条件

- READMEの手順ではBodyParts3Dのソースデータ278 MBを取得する。オンラインビューアはインストールなしでPCまたはスマートフォンのブラウザーから試せると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pnpmを一度インストールし、依存関係とPlaywrightのChromiumを準備してから、データ取得と全工程を実行する。`npm install -g pnpm` → `uv sync && pnpm install && pnpm exec playwright install chromium` → `uv run python -m pipeline fetch` → `uv run python -m pipeline all`。女性モデルをビルドする場合は最後を `uv run python -m pipeline all --body female` とする。成果物は `unreleased/dist/` に出力されるとREADMEに記載。

## 変更履歴

- 2026-12-23: 初回登録
