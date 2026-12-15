---
name: "OmniEVIE-4B"
genre: "rag"
url: "https://huggingface.co/tencent/OmniEVIE-4B"
model: "tencent/OmniEVIE-4B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "MMEB-V3のスコア、索引サイズ、検索時間はモデルカード記載の作者側の報告で、独立実測は未確認です。投稿記載のVRAM 16GB目安は確認した一次資料に記載がありません。入力・出力に対応する自然言語、日本語対応、実用環境での必要メモリは不明です。"
downloads: 4102
likes: 133
created: "2026-11-24"
updated: "2026-12-01"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2125181189778784705"]
fetched_at: "2026-12-15T08:38:52Z"
---

# OmniEVIE-4B

## 出来ること

- Tencentのモデルカードでは、テキスト、自然画像、視覚文書、動画などを対象とするマルチモーダル検索モデルと説明されています。検索結果から文書ページ内の位置や動画の時間区間を取得する機能も記載されています。

## 目的・背景

- モデルカードは、ページ内の表や図、動画内の場面など、資料中の細部を検索する用途を掲げています。MMEB-V3のスコアや検索速度は作者側の掲載値であり、独立した実測結果としては確認していません。

## 収録ファイル

- モデルカードには、BF16の4.54Bパラメータを含むmodel.safetensors、query_gate.safetensors、設定・トークナイザー関連ファイル、Sentence Transformers用の構成ファイル、チェックサム、LICENSE.txt、NOTICEが掲載されています。

## 実行条件

- モデルカード記載の公式パッケージ手順ではflash-attn>=2.7.0が必要とされています。作者はtorch 2.7.1、transformers 5.13–5.17、flash-attn 2.8.1での確認を記載しています。Sentence Transformers経由ではsentence-transformers>=6.3.0およびtransformers>=5.13.1を記載。VRAM 16GBという投稿の目安は一次資料で確認できず、必要メモリは不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、公式パッケージをインストールしてOmniEVIE.from_pretrained("tencent/OmniEVIE-4B", device="cuda")で読み込む例と、文書をエンコードしてThreeStageIndexへ追加し、テキストクエリで検索する例があります。Sentence TransformersのMultiVectorEncoderを使うテキスト検索例も掲載されています。

## 変更履歴

- 2026-12-15: 初回登録
