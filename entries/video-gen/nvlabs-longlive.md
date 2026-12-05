---
name: "LongLive Infra for Video Gen / World Model / World Action Model"
genre: "video-gen"
url: "https://github.com/NVlabs/LongLive"
repo: "NVlabs/LongLive"
license: "Apache-2.0"
stars: 2902
language: "Python"
created: "2025-09-22"
updated: "2026-11-09"
forks: 279
open_issues: 3
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 69
size_kb: 1007045
archived: false
flags: ["unverified"]
risk_notes: "READMEは複数プロジェクトをまとめた案内であり、個別プロジェクトの詳細な依存関係・実行条件はこの資料だけでは確認できない。掲載された性能値や効果はREADME中の主張で、独立実測ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:31:15.436369+00:00"
---

# LongLive Infra for Video Gen / World Model / World Action Model

> 出典の確認日時: 2026-11-24 00:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、長尺動画生成、world modelおよびworld-action modeling向けの研究・実装を4つのプロジェクトとして案内している。Long-WAMはロボット方策の学習・評価、ロボット動画生成、YAM・Franka・Unitree G1へのデプロイを用途として掲げる。LongLive-Plugは動画生成モデル向け蒸留、LongLive 2.0は長尺動画の学習・提供基盤、LongLive 1.0は入力したプロンプトに応じて生成中の動画を操作する用途として説明されている。これらはREADMEの記載であり、独立実測ではない。

## 目的・背景

- 長尺動画生成とworld-action modelingに関するNVIDIAの研究実装をまとめ、各プロジェクトのコード・文書・モデル重みをそれぞれのディレクトリに分けて提供する構成。

## 依存関係

- このREADMEだけでは各プロジェクトの依存パッケージやバージョンを確認できない。

## 実行条件

- 各プロジェクトは個別ディレクトリに分かれており、必要なプロジェクトだけsparse checkoutで取得する手順が示されている。個別のハードウェア、ソフトウェア要件はこのREADMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例としてLong-WAMを取得する手順がREADMEにある。
```bash
git clone --filter=blob:none --sparse --single-branch --branch main --depth 1 https://github.com/NVlabs/LongLive.git
cd LongLive
git sparse-checkout set Long-WAM
cd Long-WAM
```
別プロジェクトを選ぶ場合は、最後の2コマンドの`Long-WAM`を`LongLive-Plug`、`LongLive2.0`または`LongLive1.0`に置き換える。

## 変更履歴

- 2026-12-05: 初回登録
