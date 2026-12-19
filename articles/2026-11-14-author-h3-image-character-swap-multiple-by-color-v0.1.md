---
name: "H3 Image Character Swap Multiple by Color v0.1：色分けマスクで人物を置換する手順"
genre: "image-gen"
url: "https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/character-swap-image-multiple-by-color.md"
published: "2026-11-14"
flags: ["unverified"]
risk_notes: "作者の資料では実験的リリースとされ、結果は元画像・マスク・参照画像・seedにより変動する。表情・視線・頭の角度は安定して保持されず、手や服、照明、色調にも制約がある。資料記載の手順・効果は独立した実機検証をしていない。配布LoRAはMiniMax H3 Image派生物で、独立したライセンス付与はなく、基盤モデルのライセンス条件に従う。"
type: "article"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Alissonerdx/status/2122055830690480444"]
fetched_at: "2026-12-19T19:08:11.637830+00:00"
---

# H3 Image Character Swap Multiple by Color v0.1：色分けマスクで人物を置換する手順

## テーマ

- MiniMax H3 Image用LoRAとComfyUIワークフローを使い、静止画の人物を最大3人まで参照画像の人物に置き換える。元画像上の人物を赤・青・緑でマークし、各色を対応する参照画像に結び付ける。

## 著者の主張

- 作者の説明では、導入にはComfyUI 0.45.0以上、ComfyUI-BFSNodes 1.121.0以上、KJNodes（Set/Get）が必要。LoRAを `ComfyUI/models/loras/` に置き、strengthを1.0に設定する。元画像と使用色ごとの参照画像を読み込み、PickerのSegmentを押して人物を検出し、各色のタブで置換対象を選ぶ。必要ならBrushでマスクを修正してワークフローを実行する。自動プロンプトを使う場合は `prompt_override` を空欄にする。表情・視線・頭の角度が崩れた場合は、一度生成して色対応を確認し、自動プロンプトを `prompt_override` にコピーして人物ごとに表情や視線、頭の角度を短く記述し、再生成する手順が案内されている。作者はフルボディ参照画像の利用も推奨している。これらの効果・推奨は作者の資料に記載された説明であり、独立実測とは区別する。

## 裏取り・注意点

- 指定された作者のHugging Face記事を確認。記事にはワークフロー要件と操作手順が記載され、同じ作者のworkflows/READMEは対象ワークフローを「Image, up to 3 people by color」とMiniMax H3 Image向けとして掲載している。記事は結果が元画像、マスク、参照画像、seedで変わる実験的研究リリースと説明し、表情・視線・頭の角度の保持が不安定、マークした人物の手と服も置換されるなどの限界を列挙している。記事内のテスト結果や作者の効果説明を独立検証済みとは扱わない。記事・READMEから対応自然言語の明示的な記載は確認できず、日本語対応は不明。記事は対象LoRAについてH3 Image用でありH3動画モデルでは未テストと記載。ライセンス情報では対象LoRAはMiniMax H3 Image派生物で、リポジトリ独自のライセンス付与はなく基盤モデルのライセンスに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の記事（手順・制約・利用条件）：https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/character-swap-image-multiple-by-color.md
対象ワークフローを掲載する作者のworkflows/README：https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/workflows/README.md
ライセンス情報：https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/LICENSES.md

## 変更履歴

- 2026-12-19: 初回登録
