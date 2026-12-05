---
name: "Helios"
genre: "video-gen"
url: "https://github.com/PKU-YuanGroup/Helios"
repo: "PKU-YuanGroup/Helios"
license: "Apache-2.0"
stars: 2276
language: "Python"
created: "2026-03-02"
updated: "2026-11-01"
forks: 203
open_issues: 55
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 14554
archived: false
flags: ["unverified"]
risk_notes: "提示されたREADME抜粋では、完全な依存パッケージ一覧と詳細な実行手順を確認できません。性能はREADME記載の報告であり、独立実測ではありません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:31:05.881852+00:00"
---

# Helios

> 出典の確認日時: 2026-11-24 00:30 UTC ～ 2026-11-24 00:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 動画生成モデルHeliosの公式実装です。READMEは、長時間動画の生成、学習・推論コード、およびHelios-Base／Mid／Distilledの重みを公開したと説明しています。単一H100 GPUでの推論速度19.5 FPSなどの性能はREADME上の作者報告で、実機で独立に確認した値ではありません。

## 目的・背景

- READMEは、一般的な長時間動画のドリフト対策や標準的な高速化手法に頼らず、長時間動画生成の品質・一貫性と推論速度を目指すと説明しています。これらの効果は作者の説明です。

## 依存関係

- 提示されたREADME抜粋では、必要なパッケージやバージョンの一覧を確認できません。

## 実行条件

- READMEは単一H100 GPUでの推論例として19.5 FPSを報告し、性能はGPUだけでなくCPU、メモリ、CUDAドライバーにも依存すると記載しています。Ascend NPUでの対応にも言及しています。必要な最小ハードウェアやソフトウェア構成は提示された抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはリポジトリを `git clone --depth=1 https://github.com/PKU-YuanGroup/Helios.git` で取得する手順を示しています。続く環境準備・起動手順は提示されたREADME抜粋に含まれていません。

## 変更履歴

- 2026-12-05: 初回登録
