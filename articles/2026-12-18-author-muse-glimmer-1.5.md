---
name: "Muse Glimmer 1.5をローカルで実行する方法"
genre: "article"
url: "https://unsloth.ai/docs/models/muse-glimmer"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "17GB以上という4-bit実行時のRAM/VRAM目安、Terminal-Bench 4.1の34.9などのベンチマーク値はガイドの記載。独立した実機検証・ベンチマーク再現は未確認。17GBはRAMとVRAMの合計目安で、実際の必要量はコンテキスト長や実行環境により変わりうる。"
type: "article"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/UnslothAI/status/2134060308536914140"]
fetched_at: "2026-12-19T04:14:38.126819+00:00"
---

# Muse Glimmer 1.5をローカルで実行する方法

## テーマ

- Unslothの公式ガイドに基づき、Muse Glimmer 1.5 30Bの4-bit GGUFをローカルで実行する手順を紹介する。Unsloth Desktopでの実行とllama.cppでの実行を扱う。

## 著者の主張

- Unslothは、UD-Q4_K_XL 4-bit GGUF（15.7GB）について、テキストチャット用途の推奨RAM/VRAMを17GB以上と記載している。また同ガイドは、Muse Glimmer 1.5のTerminal-Bench 4.1スコアを34.9と報告している。これらはガイドに記載された値であり、独立実測を示すものではない。

## 裏取り・注意点

- ガイドでは、Unsloth DesktopのModel Hubでunsloth/Muse-Glimmer-1.5-30B-GGUFを検索し、4-bit UD-Q4_K_XLをダウンロードしてチャットを開始する手順を掲載している。llama.cppではモデルの取得・起動例と、コンテキスト長を8192から試す設定例を示す。ガイドによると必要メモリは利用可能なシステムRAMとGPUメモリの合計を目安とし、Macではユニファイドメモリを用いる。実機での動作、性能値、各環境での必要メモリは独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unsloth公式ガイド「Muse Glimmer 1.5 - How to Run Locally」。ページ記載の最終更新日は2026-12-18。https://unsloth.ai/docs/models/muse-glimmer

## 変更履歴

- 2026-12-19: 初回登録
