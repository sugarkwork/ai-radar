---
name: "~3x faster Krea2 edits, with less drift"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1ypqmpu/3x_faster_krea2_edits_with_less_drift/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "速度・画質・編集領域外の画素保持に関する結果は投稿者およびリポジトリ作者の報告で、独立した実機検証は未確認。READMEが試験済みとする設定以外のsampler・設定は未テストと記載されている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134932958188601524"]
fetched_at: "2026-12-22T07:57:13.276223+00:00"
---

# ~3x faster Krea2 edits, with less drift

## テーマ

- Krea 2 Identity Edit向けComfyUIノード「Krea 2 Efficient Edit」の仕組みと利用方法。

## 著者の主張

- 投稿者は、全体画像で編集を始め、初期ステップの予測から変更領域を特定して残りをクロップ上で処理し、結果を元画像に戻す手法を説明している。RTX 4090での例として、画像サイズや編集内容ごとの処理時間を提示し、局所編集で約1.3〜3.5倍の短縮を報告。これらは投稿者の測定報告である。

## 裏取り・注意点

- 投稿者の説明ではComfyUI Managerから「Krea 2 Efficient Edit」を検索して導入するか、ComfyUI/custom_nodesにリポジトリをcloneする。依存条件はcomfyui-krea2edit 1.2.5以降とモデル。公式リポジトリREADMEにはワークフローの接続方法、設定例、ライセンスApache-2.0が記載され、投稿の説明と概ね一致する。README記載の試験条件以外のsampler・設定は未テスト。速度や画素保持の効果は独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿記事（手順・作者の主張）: https://www.reddit.com/r/StableDiffusion/comments/1ypqmpu/3x_faster_krea2_edits_with_less_drift/\n作者の公式リポジトリREADME（導入・接続・制限・ライセンス）: https://github.com/BenDLH/comfyui-krea2-efficient-edit

## 変更履歴

- 2026-12-22: 初回登録
