---
name: "SigLIP 2 So400m (google/siglip2-so400m-patch14-224)"
genre: "image-gen"
url: "https://huggingface.co/google/siglip2-so400m-patch14-224"
model: "google/siglip2-so400m-patch14-224"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "PenGPT配布版の語彙削減、日本語プロンプトでの挙動、投稿者が報告した類似度・生成評価値は、このモデルカードでは確認できない。日本語を含む具体的な対応言語一覧も確認できないため、日本語対応は断定しない。"
downloads: 13505
likes: 7
created: "2025-02-17"
updated: "2025-02-21"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/superdoccimo/status/2125557149749154222"]
fetched_at: "2026-12-28T22:23:58+00:00"
---

# SigLIP 2 So400m (google/siglip2-so400m-patch14-224)

## 出来ること

- 画像とテキストの対応付けによるゼロショット画像分類、画像・テキスト検索、視覚エンコーダとしての利用を想定したモデル。公式モデルカードにはTransformersの分類パイプラインと画像特徴量取得の例がある。

## 目的・背景

- SigLIP 2は、SigLIPの事前学習目的に複数の手法を統合し、意味理解、位置特定、密な特徴表現の改善を目指すモデルとして説明されている。

## 収録ファイル

- 公式モデルページにモデルファイルと設定ファイルが公開されている。ページ上のモデル規模表示は1B params、ライセンス表示はApache-2.0。

## 実行条件

- 公式の利用例はTransformersを使い、パイプライン例では transformers と accelerate のインストールを案内している。直接ロードする例では AutoModel と device_map="auto" を使用。最低メモリ量や対応OSはモデルカードで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では `pipeline("zero-shot-image-classification", model="google/siglip2-so400m-patch14-224")` に画像と候補ラベルを渡して分類する。画像特徴量の取得例では `AutoModel.from_pretrained` と `AutoProcessor.from_pretrained` で読み込み、`get_image_features` を呼ぶ。

## 変更履歴

- 2026-12-28: 初回登録
