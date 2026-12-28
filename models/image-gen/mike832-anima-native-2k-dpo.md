---
name: "Anima Native 2K"
genre: "image-gen"
url: "https://huggingface.co/Mike832/anima-native-2k-dpo"
model: "Mike832/anima-native-2k-dpo"
license: "other"
downloads: 323
likes: 3
created: "2026-12-24"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "高解像度での生成結果や記載された制限は配布者の報告であり、独立した実機検証は未確認。利用には基盤モデル側の条件も関係するため、配布者記載のライセンス説明とリンク先条件を確認すること。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/sep_is_heim/status/2137362343621497296"]
fetched_at: "2026-12-28T17:47:34Z"
---

# Anima Native 2K

## 出来ること

- 作者は、Anima向けLoRAを使い、Hires Fixや追加アップスケーリングなしで1パスの2.0〜4.82MP生成を狙うモデルとして説明している。作者記載の推奨上限は約5.5MPで、6.29MPでは破綻すると報告されている。これらの効果・制限は作者の報告であり、独立検証は未確認。

## 目的・背景

- Animaで高解像度画像を1パス生成するためのLoRA。作者は通常のAnima系とAnima-Gem-3.8B v1で構造が異なるため、対応するファイルを選ぶよう案内している。

## 収録ファイル

- モデルカード記載の配布チェックポイントは、Anima Base / WAI-Anima v1.0向け `anima_native_2k_v1.safetensors`（48.03 MB）と、Anima-Gem-3.8B v1向け `anima_native_2k_gem38b_v1.safetensors`（70.05 MB）。作者は両者を互換でないと説明。

## 実行条件

- 対応基盤はAnima Base / WAI-Anima v1.0（28L）またはAnima-Gem-3.8B v1（52L）。作者記載の例では、前者はDPM++ 2M SDE / simple・25 steps・LoRA強度1.0、後者はeuler / beta・28 steps・強度0.8〜1.0。CFGはどちらも3.5〜4.0。Turboとの併用は元投稿でも未確認とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 利用する基盤モデルに対応したチェックポイントを選び、作者が示す推奨解像度・サンプラー・ステップ数・CFG・LoRA強度で読み込む。例として2:3では1664×2496または1792×2688、正方形では2048×2048が掲載されている。チェックポイントのSHA256SUMS.txtによる確認方法も案内されている。

## 変更履歴

- 2026-12-28: 初回登録
