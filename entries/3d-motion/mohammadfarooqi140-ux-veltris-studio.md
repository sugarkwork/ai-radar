---
name: "Veltris Studio"
genre: "3d-motion"
url: "https://github.com/mohammadfarooqi140-ux/veltris-studio"
repo: "mohammadfarooqi140-ux/veltris-studio"
license: "Apache-2.0"
stars: 19
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-19"
forks: 1
open_issues: 4
commits_30d: 55
commit_cadence: "daily"
commits_90d: 55
size_kb: 16411
archived: false
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。公開ポータブル版は署名なしのアルファ版。READMEはmacOS・ARMのポータブル版非対応とGPUレンダリング開発中を明記している。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134129095936250089"]
fetched_at: "2026-12-22T14:21:33.041099+00:00"
---

# Veltris Studio

## 出来ること

- READMEによると、名前付きオブジェクト、マテリアル、メッシュ、アニメーショントラックの確認・変更、シーンの検証・保存・再読込・書き出しが可能。手続き的な形状をその場で再構築する機能も説明されている。

## 目的・背景

- コーディングエージェントや開発者がローカルで3Dシーンを作成・編集するためのエンジン。通常のワークフローにホスト型モデルのアカウントは不要とされる。

## 依存関係

- READMEはポータブル版とソースビルドの導入経路を案内している。個別のソフトウェア依存関係は添付範囲では不明。

## 実行条件

- v0.1.0-alpha.3の公開ポータブル版はWindows x64とUbuntu 24.04 x64。ローカルCPUレンダリングを使用するとの記載がある。macOS・ARMはポータブル版非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのプロンプトを、ファイル操作と実行権限を許可したローカルのコーディングエージェントに渡す手順が紹介されている。対象OSを確認し、同一リリースのインストーラー・アーカイブ・マニフェスト・SHA256SUMS.txtを取得してハッシュを照合する。保護機能は無効化しない。浮島のシーンを作成し、レンダー・ネイティブプロジェクト・GLBを出力して再読込を確認するよう依頼する。

## 変更履歴

- 2026-12-22: 初回登録
