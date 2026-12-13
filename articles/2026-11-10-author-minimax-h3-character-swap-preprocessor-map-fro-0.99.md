---
name: "MiniMax H3 Character Swap Preprocessor Map Fro 0.99 の使い方"
genre: "article"
url: "https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/character-swap-preprocessor-map.md"
published: "2026-11-10"
flags: ["low-quality", "unverified"]
risk_notes: "記事は結果のばらつきと、低解像度例では細部や顔などがぼやけることを明記しています。 作者は実験的なLoRAと説明しており、掲載例は低解像度プレビューで、結果は動画・参照画像・マーク・生成設定により変わるとしています。実用性と再現性は未確認です。"
type: "article"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/Alissonerdx/status/2121486050803474681"]
fetched_at: "2026-12-13T21:19:21.621964+00:00"
---

# MiniMax H3 Character Swap Preprocessor Map Fro 0.99 の使い方

## テーマ

- MiniMax H3 Ref2VA向けの色分けガイドを使った複数人物の入れ替え手順。対象は動画ワークフローです。

## 著者の主張

- 作者の説明では、この125.7 MBのLoRAは、色付きの法線マップまたは色付きDWPose骨格で置換対象を指定し、参照画像の外見を適用します。動画ワークフローでは、赤・青・緑がそれぞれPicture 1・2・3に対応します。

## 裏取り・注意点

- 記事記載の手順: LoRAを`ComfyUI/models/loras/`に置いて動画ワークフローを開き、元動画と人物参照画像を読み込みます。BFS Video Segment Pickerで対象を分割・選択してApply fixを実行し、サンプリング前にhybrid previewを確認します。Pickerのスタイルとconditioning modeを一致させ、法線マップの場合は`normal map inside mask`と`normal map guide`、DWPoseの場合は`openpose + face`と`DWPose guide`を使います。記事によると、必要なノード用にBFSNodes 1.120.0以降、VideoHelperSuite、ComfyUI ControlNet Aux、ComfyUI RMBGが必要です。作者は低解像度の例であること、結果が入力や設定によって変わることを明記しています。記載内容の実機動作は独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者の手順記事](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/character-swap-preprocessor-map.md) · [記事の変更履歴](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/commits/main/docs/character-swap-preprocessor-map.md)

## 変更履歴

- 2026-12-13: 初回登録
