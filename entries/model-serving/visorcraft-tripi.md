---
name: "TriPi"
genre: "model-serving"
url: "https://github.com/visorcraft/tripi"
flags: ["unverified"]
risk_notes: "投稿記載の機能一覧、32モデル・101ベンチマーク対象、およびKV-Page Scoringの速度向上値は、提示されたREADME範囲では個別に確認できていません。ライセンスも取得済みメタデータでは不明です。 GitHub APIでライセンスを確認できていません。"
repo: "visorcraft/tripi"
stars: 14
forks: 3
open_issues: 0
size_kb: 8265
language: "C"
created: "2026-12-13"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VisorCraft/status/2135517036352823574"]
fetched_at: "2026-12-23T00:04:37.864277+00:00"
---

# TriPi

## 出来ること

- 公式READMEは、CIX P1（Sky1 / CD8180）向けの異種LLM推論エンジンと説明しています。元投稿では、複数プロトコルのサーバー、生成制御、監視、Web UIなどを追加機能として紹介していますが、これらの詳細は提示されたREADME範囲では照合できていません。

## 目的・背景

- READMEによると、CIX P1 SoCのNPU、CPU、GPU、VPUを連携させる構成です。

## 依存関係

- READMEはCIX P1（Sky1 / CD8180）システムを対象として記載しています。その他の依存関係は提示範囲から確認できません。

## 実行条件

- READMEには、対応GGUFから `make -j8` でビルドし、`build/` 内のネイティブバイナリを実行する案内があります。対応モデルごとの条件や必要なドライバー・権限・クロック設定はリンク先のガイドを参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の概要手順は、対応GGUFを用意し、`make -j8` でビルドして `build/` 内のネイティブバイナリを実行することです。モデル別の具体的なコマンドはREADMEが案内するモデルガイドに記載されています。

## 変更履歴

- 2026-12-23: 初回登録
