---
name: "Grand Theft GPU: ゲームプレイデータ収集機能を備えた3Dゲームの構築"
genre: "article"
url: "https://huggingface.co/blog/harpreetsahota/grand-theft-gpu-san-silicon"
published: "2026-12-08"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Chenfacai0/status/2133340144019161433"]
fetched_at: "2026-12-25T18:35:17.648070+00:00"
---

# Grand Theft GPU: ゲームプレイデータ収集機能を備えた3Dゲームの構築

## テーマ

- Three.jsとRapierによるブラウザー上の3Dゲームに、ゲームプレイデータ収集を組み込む構成を紹介する作者本人の技術記事。

## 著者の主張

- 記事によると、Hugging Face Space上のゲームは、共通の時刻基準でキャンバス映像、キーボード・マウス操作、毎秒1回の構造化ワールド状態を記録する設計。記事は、記録データを行動模倣や視覚・行動モデル、ワールドモデルの研究に利用する構想を述べている。これは著者が説明する目的であり、学習済みモデルの性能を示すものではない。

## 裏取り・注意点

- 記事本文には、映像を25 fpsで取得する方法、入力イベントの記録形式、`VITE_SESSION_STATE=1`で有効になるワールド状態サンプラー、Hugging Face Datasetへの同期方法が具体的に記載されている。技術手順の根拠は記事そのもの。実装や収集データの品質、研究用途での有効性は独立に検証していない。著者も、現段階で示したのはデータ収集システムであり、高性能なワールドモデルを訓練した結果ではないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Harpreet Sahota, “Grand Theft GPU: Building an Open-Source 3D Game With Coding Agents to Collect Gameplay Data on Hugging Face Spaces,” Hugging Face Blog。記事にはデータ収集の実装説明とローカル実行手順が掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
