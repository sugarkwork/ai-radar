---
name: "Claude MythosによるAMD GPU向け移植の短縮をAnthropicが報告"
genre: "article"
url: "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-says-claude-mythos-slashed-software-work-to-onboard-amd-gpus-from-up-to-12-months-to-around-three-days-writing-almost-100-percent-of-kernels-autonomously-chips-away-at-nvidias-cuda-moat"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "約3日という報告は1モデルのプロンプト処理が対象。独立実測やNVIDIA GPUとの性能比較は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:47:40.169985+00:00"
---

# Claude MythosによるAMD GPU向け移植の短縮をAnthropicが報告

## テーマ

- Claude Mythos Previewを利用したAMD MI355X向けGPUカーネルの移植事例。

## 著者の主張

- Shane Downingは、Anthropicが1モデルのプロンプト処理を実用的とする性能水準まで約3日で移植し、カーネルのほぼ全てをMythosが移植または作成したと報じる。従来は6〜12か月を要したという。著者はGPUソフトウェア移植の自動化がCUDAの優位性に影響し得ると論じている。

## 裏取り・注意点

- 数値はAnthropicの投資家向け説明に由来する。対象は1モデルのプロンプト処理に限定され、推論全体の移植期間を示すものではない。Anthropicの公式目論見書はAMDを含む複数のチップ系統への対応を説明している。具体的な移植手順、再現条件、独立した性能測定は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tom's Hardware（2026-11-16、Shane Downing）。関連一次資料はAnthropicの[公式目論見書](https://ipo.anthropic.com/documents/us/prospectus.pdf)と[ロードショー告知](https://www.anthropic.com/news/roadshow-launch)。

## 変更履歴

- 2026-12-23: 初回登録
