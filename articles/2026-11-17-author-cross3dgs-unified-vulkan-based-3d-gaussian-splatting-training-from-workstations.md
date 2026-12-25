---
name: "Cross3DGS: Unified Vulkan-Based 3D Gaussian Splatting Training from Workstations to Mobile Devices"
genre: "article"
url: "https://arxiv.org/abs/2611.22240"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "投稿にある28〜46分、SfMの19〜30分、学習の7〜18分という時間は、確認したarXiv要約ページの記載では照合できていないため、論文本文の該当箇所と条件をここでは確認済み事実として扱わない。論文の性能・品質結果は著者らの実験報告であり、独立実測ではない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123642496206975317"]
fetched_at: "2026-12-25T09:31:06.036575+00:00"
---

# Cross3DGS: Unified Vulkan-Based 3D Gaussian Splatting Training from Workstations to Mobile Devices

## テーマ

- Cross3DGSは、ワークステーションからスマートフォンまでを対象に、Vulkanで3D Gaussian Splatting（3DGS）を学習するクロスベンダー・クロスプラットフォームの手法を扱う論文。

## 著者の主張

- 著者らは、GPUの制限・作業量・既知のドライバー問題で実行可能なスケジュールを絞り、固定の優先順で端末ごとの実行方法を選ぶと説明している。論文要約では、計測したNVIDIA、Intel、Arm、Qualcomm、AMD、AppleのGPU構成（Android端末とiPhoneを含む）で、標準品質として定義した30,000更新・最大100万Gaussianの学習を完了したと報告。また、モバイルアプリで撮影したシーンを端末内でモデル化して閲覧できるとしている。

## 裏取り・注意点

- 上記の機能と評価値は論文の著者による説明・実験報告で、独立した再現確認ではない。投稿に記載されたモバイル処理時間の内訳は、今回確認した論文の要約ページでは検証できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。タイトル、著者、公開日、要約に記載された手法・評価結果を確認。

## 変更履歴

- 2026-12-25: 初回登録
