---
name: "qat-transfer"
genre: "eval"
url: "https://github.com/gladia-research-group/qat-transfer"
repo: "gladia-research-group/qat-transfer"
license: "unknown"
stars: 5
language: "Python"
created: "2026-09-30"
updated: "2026-11-05"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 671
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度改善幅や転送効果は著者らの報告で、独立した実測として確認したものではありません。ライセンスは不明です。PV-Tuning用donorチェックポイントは22件中5件のみ公開とREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132658406884290782"]
fetched_at: "2026-12-26T12:15:27.934907+00:00"
---

# qat-transfer

## 出来ること

- READMEでは、donorタスクのFPとQATチェックポイントの差分をquantization vectorとして求め、receiverタスクのFPチェックポイントへ加える手法を説明しています。画像・テキスト系バックボーンとVAEのチェックポイント、実験・分析・作図用コードを含むと記載されています。

## 目的・背景

- READMEによると、受信側タスクでQATを行わずに、PTQ後の精度改善を狙う研究実装です。精度改善などの結果はREADMEに記載された著者らの主張です。

## 依存関係

- README記載のセットアップはPython 3.11とuvを前提とし、リポジトリのルートで`uv sync`を実行します。データセットはHugging Faceまたはtorchvision経由で取得すると説明されています。

## 実行条件

- READMEは、Hydraスクリプトをリポジトリルートから起動するよう指定しています。`.env`の設定が必要で、Slurm向けの変数はSlurm投入時のみ必要と記載されています。配布済みチェックポイントの取得例もREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてルートへ移動し、`uv sync`を実行、`.env.example`を`.env`へコピーして値を設定する流れです。データセットやチェックポイントの取得には別途ネットワークと保存容量が必要です。

## 変更履歴

- 2026-12-26: 初回登録
