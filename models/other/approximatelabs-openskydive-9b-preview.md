---
name: "OpenSkydive-9B v0.2 preview"
genre: "other"
url: "https://huggingface.co/approximatelabs/OpenSkydive-9B-preview"
flags: ["unverified"]
risk_notes: "評価値は作者の報告。モデルカードを直接取得できず、配布物全体のライセンスと利用制限、導入手順は未確認。投稿の誤クリック率1%は対象不在時の拒否率98～100%と条件が異なり、一律には確認できない。"
model: "approximatelabs/OpenSkydive-9B-preview"
downloads: 104
likes: 3
created: "2026-12-18"
updated: "2026-12-19"
license: "other"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134499040058397028"]
fetched_at: "2026-12-21T10:03:11Z"
---

# OpenSkydive-9B v0.2 preview

## 出来ること

- 作者によると、画面を見ながらマウス操作を行い、連続ドラッグ、画面注釈、対象不在時の操作拒否、音声による中断に対応する。作者のComponentBench評価では73/96件成功。ScreenSpot-Proの2回観察評価では45.8%から40.4%に低下した。

## 目的・背景

- ローカルでのPC操作を想定した9Bモデル。作者は長い操作手順には別の非同期プランナーを組み合わせている。OSWorld Holdout-60では同一構成の単純なプランナーで20/60件成功と報告している。

## 収録ファイル

- 作者の研究ページは重み、実験用ルーター、マージスクリプト、学習スクリプトとログ、デモを収録すると説明する。配布先のファイル一覧は直接確認できなかった。

## 実行条件

- 作者の測定環境はRTX PRO 6000。公式紹介ではfp8-KV SASH構成のGPUメモリ使用量は17.8～19.2GB。OS別の対応範囲と最小構成は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 指定のHugging Face配布先で重みを入手する構成。作者は研究ページから操作用ハーネスと評価資料を案内している。具体的な起動コマンドは確認できなかった。

## 変更履歴

- 2026-12-22: 初回登録
