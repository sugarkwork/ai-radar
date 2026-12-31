---
name: "Hy4.1-flash Uncensored — Basalt + DFly2.1 Packs"
genre: "model-serving"
url: "https://huggingface.co/Provider/Hy4.1-flash-Uncensored-Basalt"
model: "Provider/Hy4.1-flash-Uncensored-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "RTX 5070 TiとRTX PRO 6000での速度・VRAM・RAM値、および「uncensored」や機能維持に関する評価は配布者がモデルカードで報告した内容で、独立検証は確認できていない。モデルカードの利用例はNVFP4版で8K contextを推奨し、1M contextはベースモデルの仕様として記載されているため、この配布物での長文脈性能は別途確認が必要。"
downloads: 63565
likes: 7
created: "2026-12-24"
updated: "2026-12-30"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/crazyMLguy/status/2138518295213187292"]
fetched_at: "2026-12-31T07:20:01.021858+00:00"
---

# Hy4.1-flash Uncensored — Basalt + DFly2.1 Packs

## 出来ること

- Tencent Hy4.1-flashを基にしたBasalt形式のNVFP4およびQ6_K-Q5_Kパックを配布。モデルカードにはDFly2.1 speculative drafting同梱、画像入力対応、Basaltでのサービング手順が記載されている。配布者は過剰拒否の低減を意図したabliterationを行ったと説明している。

## 目的・背景

- 配布者の説明では、Hy4.1-flashの拒否応答方向を抽出し、指定した層のdense residual-writing tensorへ射影処理を行うことで、ルーティングexpertとEngramテーブルを変更せずに過剰拒否を抑えることを目的としている。これは配布者による手法説明であり、効果の独立確認を示すものではない。

## 収録ファイル

- NVFP4版 `Hy4.1-flash-Uncensored-NVFP4.basalt`（記載サイズ147.86 GiB、Basalt v0.12.0以降向け）と、Q6_K-Q5_K版 `Hy4.1-flash-Uncensored-Q6_K-Q5_K.basalt`（記載サイズ172.77 GiB、Basalt v0.12.0以降向け）。カードには変換用スクリプト、拒否方向データ、技術説明文書へのリンクも記載されている。

## 実行条件

- 配布者はBasalt v0.12.0以降を指定。Basalt公式ページによると、NVIDIA Blackwell GPU、CUDA 13、R580以降のドライバーが必要で、モデルがVRAMに収まらない場合は追加のシステムRAMを使う。配布者はRTX 5070 Ti 16GB環境で70.2GB RAMとNVMe上のcold expertsを使ったと報告している。Tencentのライセンス条件はLICENSEで確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載例: `basalt serve Hy4.1-flash-Uncensored-NVFP4.basalt --host 127.0.0.1 --port 8080`。Q6_K-Q5_K版も同様に起動できる。カードではNVFP4版について8K contextを推奨し、64K contextの指定例として `--max-context 65536` を掲載している。

## 変更履歴

- 2026-12-31: 初回登録
