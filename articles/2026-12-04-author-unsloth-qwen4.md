---
name: "UnslothのQwen4ファインチューニングガイド"
genre: "article"
url: "https://unsloth.ai/docs/models/qwen4/train"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "8GB VRAMでの学習、速度・VRAM削減、精度に関する記述はUnslothの説明・ベンチマークであり、独立した動作確認ではない。記事内の比較は40ステップ、RTX PRO 6000 96GB等の記載条件に限られる。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2134058781114085775"]
fetched_at: "2026-12-23T04:19:17.953545+00:00"
---

# UnslothのQwen4ファインチューニングガイド

## テーマ

- Unslothを使いQwen4-35B-A3BをGGUFからファインチューニングする方法。Desktopでの操作手順とPythonのSFTレシピを説明する。

## 著者の主張

- 記事は、DesktopではQwen4 GGUFとデータセットを選び、LoRA、Auto offload、初期設定として1024 tokens・batch size 1・gradient accumulation 4で学習を開始する手順を示す。Python例ではmessages.jsonlを用意し、Unsloth等をインストールしてGGUFを読み込み、LoRAを設定してSFTTrainerで30ステップ学習し保存する。記事は8GB VRAMでの学習や他の最適化構成に対する速度・VRAM・精度の主張も記載しているが、これらは著者側の説明である。

## 裏取り・注意点

- 記事中の手順、依存バージョン、設定値、比較条件を公式ガイドで確認した。記事掲載のベンチマークはRTX PRO 6000 96GBで40ステップ等の条件付きであり、あらゆる環境で同じ結果になることを示すものではない。独立した再現確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unsloth公式ガイド: https://unsloth.ai/docs/models/qwen4/train
Unsloth公式ブログ一覧（Qwen4 35B-A3B、2026-12-04）: https://unsloth.ai/blog

## 変更履歴

- 2026-12-23: 初回登録
