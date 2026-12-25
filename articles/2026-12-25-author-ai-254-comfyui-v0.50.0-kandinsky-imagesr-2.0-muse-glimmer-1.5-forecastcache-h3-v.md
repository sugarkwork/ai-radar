---
name: "生成AI研究室(254) ComfyUI v0.50.0 に入ったもの——Kandinsky ImageSR 2.0、Muse Glimmer 1.5、ForecastCache、H3 静止画 VAE の高速化。あわせて CrispVAE v0.3.0 と 16GB での他者実測"
genre: "article"
url: "https://make-profit.net/2026/12/25/genai-lab-254-comfyui-v0-50-0-release-notes-kandinsky-imagesr-2-0-pr-18511-muse-glimmer-1-5-30b-native-18589-forecastcache-18626-h3-still-vae-tile-batch-18572-dflash-qwen-crispvae-v0-3-0-16gb-rtx-5070/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "257.7→91.4秒は記事が紹介する第三者のTelaフォークとの比較。元の計測投稿と計測条件の全項目は独立確認できていない。CrispVAE単体による高速化率としては扱えない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2136254926758293557"]
fetched_at: "2026-12-25T01:21:38.530862+00:00"
---

# 生成AI研究室(254) ComfyUI v0.50.0 に入ったもの——Kandinsky ImageSR 2.0、Muse Glimmer 1.5、ForecastCache、H3 静止画 VAE の高速化。あわせて CrispVAE v0.3.0 と 16GB での他者実測

## テーマ

- ComfyUI v0.50.0 の5件の変更と、別配布の MiniMax H3 CrispVAE v0.3.0 の構成・性能報告を整理した記事。

## 著者の主張

- Kandinsky ImageSR 2.0、Muse-Glimmer-1.5-30B、ForecastCache、H3静止画VAEのタイル行単位の復元、Qwen向けDFlash M8/M16を紹介。CrispVAEのエンコーダ統合版はVAE読込ノード1個で扱えると説明する。第三者報告として、RTX 5070 Ti 16GB、1280×736・5秒・TurboFusion8s・8ステップ・Ref2V・音声付きで、ComfyUI 257.7秒、Telaフォーク91.4秒（初回98.0秒）を掲載。著者は差の大部分をDiT部分の212.0→71.5秒と説明している。

## 裏取り・注意点

- 公式変更履歴でKandinsky、Muse-Glimmer、ForecastCache、DFlashの対応を確認。PR #18572 はMiniMax H3静止画のタイル行をまとめてデコーダへ渡す変更。CrispVAEは別配布で、記事のTela比較はフォークを使用している。性能数値は著者が紹介する配布元・第三者の報告値で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [元記事](https://make-profit.net/2026/12/25/genai-lab-254-comfyui-v0-50-0-release-notes-kandinsky-imagesr-2-0-pr-18511-muse-glimmer-1-5-30b-native-18589-forecastcache-18626-h3-still-vae-tile-batch-18572-dflash-qwen-crispvae-v0-3-0-16gb-rtx-5070/) / [ComfyUI v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0) / [公式変更履歴](https://docs.comfy.org/changelog) / [H3 PR](https://github.com/Comfy-Org/ComfyUI/pull/18572) / [ForecastCache PR](https://github.com/Comfy-Org/ComfyUI/pull/18626) / [CrispVAE配布元](https://github.com/dheeai/ComfyUI-H3-CrispVAE)

## 変更履歴

- 2026-12-25: 初回登録
