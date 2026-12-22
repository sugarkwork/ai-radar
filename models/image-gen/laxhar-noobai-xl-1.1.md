---
name: "NoobAI XL 1.1"
genre: "image-gen"
url: "https://huggingface.co/Laxhar/noobai-XL-1.1"
model: "Laxhar/noobai-XL-1.1"
license: "other"
flags: ["unverified"]
risk_notes: "投稿の画質・キャラクター認識に関する最上級の評価は裏付け未確認。公式モデルカードは商用利用を禁止し、派生物の公開と制作手順の共有を要求している。"
downloads: 669614
likes: 236
created: "2024-11-21"
updated: "2025-09-08"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/freeman1266/status/2134969057862369290"]
fetched_at: "2026-12-22T14:14:55Z"
---

# NoobAI XL 1.1

## 出来ること

- テキストとタグから画像を生成する拡散モデル。公式カードにプロンプトの書式と生成設定がある。

## 目的・背景

- Laxhar LabによるNoobAI XL 1.0の追加学習版。Illustrious XL系を基に、Danbooruとe621の画像・タグを学習に利用したと説明されている。動画生成機能は対象外。

## 収録ファイル

- NoobAI-XL-v1.1.safetensors、README.md。Hugging FaceでDiffusers形式も案内されている。

## 実行条件

- 公式カードのDiffusers例はPyTorch、diffusers、transformers、accelerateを使用。CUDAの例があり、Apple向けにmpsへの変更を案内。必要VRAM容量は不明。商用利用は禁止。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのタグ順序は人数、キャラクター、作品、作者、特殊タグ、一般タグ、その他。推奨値はCFG 5～6、25～30ステップ、Euler a、約1024×1024相当の画素数。例として masterpiece, best quality, newest, absurdres, highres, safe を先頭に置く。公式カードのDiffusers例では対象モデルを読み込み、プロンプトを渡して images[0] を取得する。

## 変更履歴

- 2026-12-22: 初回登録
