---
name: "LLaDA3.0-Air-Preview"
genre: "other"
url: "https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview"
model: "inclusionAI/LLaDA3.0-Air-Preview"
license: "mit"
flags: ["unverified"]
risk_notes: "日本語を含む対応言語の範囲はモデルカードで確認できない。速度値は配布者の評価結果で、独立実測ではない。"
downloads: 214
likes: 43
created: "2026-12-30"
updated: "2026-12-30"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/rS_alonewolf/status/2138726900432335310"]
fetched_at: "2027-01-01T00:29:39Z"
---

# LLaDA3.0-Air-Preview

## 出来ること

- テキストと画像を入力できるvision-language model。モデルカードは、同一BF16モデルの自己投機デコーディング(Self-Spec)と通常の自己回帰デコーディング(AR)を比較し、一般タスクでend-to-end 3.27倍、vision-languageタスクで2.58倍と報告している。速度はワークロード、ハードウェア、サービング設定で変わると配布者は説明している。

## 目的・背景

- 通常の自己回帰生成に加え、block diffusionで複数トークンを並列に下書きし、同一モデルの自己回帰パスで検証するSelf-Specを提供する。モデルカードによれば別のdraft modelは不要。基盤は124B-A5.5B MoEのLing-3.2-Air。

## 収録ファイル

- Hugging Faceリポジトリでモデル重み等を配布。カード記載のフルスナップショットは約233 GiB。重みのライセンスはMIT。ベースモデルの第三者通知と付属コードのライセンスも別途確認するようカードに記載がある。

## 実行条件

- モデルカードのSGLang起動例はLinux、BF16とFlashAttention-3対応GPU 4基、asahi/llada3_moeブランチのSGLangを指定。tensor parallel sizeは4、同時アクティブリクエストは1。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順ではHugging Face CLIでモデルスナップショットを取得し、SGLangのlaunch_serverを起動する。Self-Specは--llada3-fast self-specで指定。VisionリクエストをOpenAI互換の/v1/chat/completionsへ送る例も掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
