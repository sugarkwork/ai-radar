---
name: "Fooocus"
genre: "image-gen"
url: "https://github.com/lllyasviel/Fooocus"
repo: "lllyasviel/Fooocus"
stars: 54141
forks: 8570
open_issues: 318
size_kb: 34158
language: "Python"
created: "2023-08-09"
updated: "2025-12-01"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/PeiZuiYY04/status/2134428135924150673"]
fetched_at: "2026-12-21T15:04:52.172192+00:00"
---

# Fooocus

## 出来ること

- SDXLベースのローカル画像生成。テキストからの生成、画像のバリエーション、拡大、インペイント、アウトペイント、画像プロンプトを利用できると公式READMEに記載されている。

## 目的・背景

- プロンプトと画像に集中できるよう、手動調整や導入操作を減らす設計。作者によると現在は限定的なLTSで、更新は不具合修正に限定される。実用性・再現性は未確認。

## 依存関係

- Gradioを使用し、画像生成はStable Diffusion XLに基づく。初回起動時に既定モデルを取得する。初回インペイント時には専用モデル約1.28GBを追加取得する。

## 実行条件

- READMEのWindows向け最低条件はNVIDIA GPUのVRAM 4GB、RAM 8GB。Windowsの仮想メモリを利用する構成。GPL-3.0。モデルの取得に必要な通信と保存容量を確保する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式READMEからWindows版v2.5.0のアーカイブを取得する。
2. 展開して run.bat を起動する。
3. 初回のモデル取得を待ち、ブラウザー画面でプロンプトを入力して生成する。

## 変更履歴

- 2026-12-22: 初回登録
