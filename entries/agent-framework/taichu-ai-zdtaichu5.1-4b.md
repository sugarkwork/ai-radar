---
name: "ZDTaichu5.1-4B"
genre: "agent-framework"
url: "https://github.com/Taichu-AI/ZDTaichu5.1-4B"
repo: "Taichu-AI/ZDTaichu5.1-4B"
license: "Apache-2.0"
language: "Python"
commit_cadence: "monthly"
open_issues: 0
size_kb: 111372
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたベンチマーク値や実機デモの結果は作者の報告で、独立検証は未確認。提示されたREADME本文は末尾が途中で切れているため、依存関係と実行条件は確認できない。"
stars: 2516
forks: 2
created: "2026-12-18"
updated: "2026-12-20"
commits_30d: 1
commits_90d: 1
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2135949854593466810"]
fetched_at: "2026-12-24T11:06:28.226549+00:00"
---

# ZDTaichu5.1-4B

## 出来ること

- READMEによると、テキスト・画像・動画を入力し、自然言語の推論、構造化された行動計画、Python形式のロボット制御プログラムを生成する4Bマルチモーダルモデル。PyRUAハーネスを通じてVLAツールまたは直接EEF制御を使い、複数のシミュレーション環境と実機ロボットに対応すると説明されている。

## 目的・背景

- 物理世界の理解と長期にわたるロボット操作を目的とする。READMEでは、コードを方策として使う閉ループ再計画、失敗試行からの復旧・サブゴール学習、複数環境での共同学習、非同期オンラインRLを技術要素として挙げている。

## 依存関係

- READMEでは学習・ロールアウト技術としてverl、NVIDIA Megatron Bridge、vLLMを挙げている。推論・実行に必要な依存関係の全体は提示された本文から確認できない。

## 実行条件

- モデルは4Bパラメータで、コンテキスト長は最大256KトークンとREADMEに記載。必要なハードウェア、OS、ソフトウェア版などの実行条件は提示された本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文にはQuick Startの見出しへのリンクはあるが、実行手順の本文が含まれていないため、再現可能な最短手順は確認できない。

## 変更履歴

- 2026-12-24: 初回登録
