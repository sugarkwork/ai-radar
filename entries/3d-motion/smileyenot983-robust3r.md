---
name: "Robust3R"
genre: "3d-motion"
url: "https://github.com/smileyenot983/robust3r"
repo: "smileyenot983/robust3r"
license: "unknown"
stars: 2
language: "Python"
created: "2026-08-28"
updated: "2026-12-12"
forks: 1
open_issues: 1
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 242417
archived: false
flags: ["unverified"]
risk_notes: "READMEは、ベンチマーク用データ一式の公開と、現行コードで公開ベンチマーク全体を実行できるかの確認をTODOとしている。実用性と再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129931434936729849"]
fetched_at: "2027-01-02T10:08:04.334755+00:00"
---

# Robust3R

## 出来ること

- 公式READMEによると、RGBと任意の深度・カメラ姿勢・キャリブレーション情報を使い、シーンを逐次的に3D再構成するモデル。深度エンコーダーと再帰的なシーン状態により、RGBが欠けている間も利用可能な深度で再構成を続けると説明されている。READMEの例では、ScanNetのオフィス画像で11〜30番目のビューのRGBを非表示にし、深度を利用している。

## 目的・背景

- 不完全なRGB観測や信頼性の低い幾何情報を含むシーケンスからのフィードフォワード3D再構成を目的とする研究。READMEはAAAI 2027の論文として紹介している。

## 依存関係

- README本文には依存パッケージの一覧やバージョンの記載なし。

## 実行条件

- READMEはリポジトリのルートからコマンドを実行するよう案内し、インストール・推論・Docker Compose・学習・評価・データ準備の資料へリンクしている。具体的な環境要件は添付README本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する開始資料は「Installation and usage」（INSTALL.md）。Docker Composeを使う場合は `docker compose -f docker/docker-compose.yaml` を使用する。具体的なセットアップ手順はリンク先資料に記載される。

## 変更履歴

- 2027-01-02: 初回登録
