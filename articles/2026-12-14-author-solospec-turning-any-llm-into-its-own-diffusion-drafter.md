---
name: "SoloSpec: Turning Any LLM into Its Own Diffusion Drafter"
genre: "model-serving"
url: "https://nvlabs.github.io/SoloSpec/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "投稿文の比較値は、公式資料ではRTX PRO 6000・Qwen3.8-27B (NVFP4) などの条件付き評価として示されている。別GPUや推論エンジンで同じ速度になるとは限らない。記事・READMEの記載を独立実測したものではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2132966963051896849"]
fetched_at: "2026-12-26T08:19:40.859043+00:00"
---

# SoloSpec: Turning Any LLM into Its Own Diffusion Drafter

## テーマ

- SoloSpecは、凍結した自己回帰言語モデルにLoRAアダプターを加え、複数トークンのドラフト生成と因果的な検証を同じモデルで行う投機的デコーディング手法。公式解説ページは仕組みや関連技法を説明し、論文へのリンクも掲載している。

## 著者の主張

- NVIDIAの資料は、ドラフト時にLoRAを有効にしてブロックを並列予測し、検証時にはLoRAを無効にして因果的に採点すると説明する。論文の図ではQwen3.8-27B (NVFP4) のRTX PRO 6000評価について、SoloSpecは通常の自己回帰生成比3.07倍、DFlash2は2.67倍としている。著者らは評価条件下での結果として報告しており、一般環境での速度を保証するものではない。

## 裏取り・注意点

- 論文の図注に測定条件としてRTX PRO 6000、温度1、mixed entropy data、入力系列長最大191K、SGLangが記載されている。公式GitHub READMEはQwen3.8-27Bを含むモデル構成や提供状況を案内し、PyTorch手順では短いプロンプトの実行に80 GB以上のBF16対応NVIDIA GPUを実用上の開始点として挙げている。投稿文の各手法の数値はこの特定条件の比較として扱う。実機での独立検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式解説: https://nvlabs.github.io/SoloSpec/ ／ 論文（公開日・評価図）: https://nvlabs.github.io/SoloSpec/downloads/SoloSpec.pdf ／ 公式リポジトリREADME: https://github.com/NVlabs/SoloSpec/blob/main/README.md ／ PyTorch手順: https://github.com/NVlabs/SoloSpec/blob/main/docs/PYTORCH.md

## 変更履歴

- 2026-12-26: 初回登録
