---
name: "SenseNova-Decision-4B"
genre: "eval"
url: "https://huggingface.co/sensenova/SenseNova-Decision-4B"
model: "sensenova/SenseNova-Decision-4B"
license: "apache-2.0"
downloads: 368
likes: 59
created: "2026-12-21"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "Decision Index 0.4.1のスコアは配布者の公開結果で、独立再現は未確認。配布者は本番利用前に用途に合った独立データで精度と確率校正を評価するよう案内している。4bit版のVRAM約3.24GBおよび文章41ms・画像125msの実行時間は、確認した公式モデルカードでは裏付けられなかった。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2136225296693252524"]
fetched_at: "2026-12-25T11:44:06.091885+00:00"
---

# SenseNova-Decision-4B

## 出来ること

- SenseNovaのモデルカードによると、テキスト・画像・動画を入力として、最大255候補の選択肢判定、文の真偽確率、1〜10段階の評価、画像内の物体位置（bounding box）、動画内イベントの開始・終了時刻をJSONで出力する。用途例として意図分類、ツールへの振り分け、根拠選択、内容検証が挙げられている。自由形式の文章生成には対応しない。

## 目的・背景

- 構造化予測、空間位置特定、時間位置特定を単一のモデルで扱う判断特化型モデルとして公開された。モデルカードはQwen3.5の視覚言語バックボーンにタスク別の予測ヘッドを追加し、自己回帰生成を行わず1回のforward passで候補確率や位置情報を出す構成と説明している。

## 収録ファイル

- Hugging Face配布物にはBF16のSafetensors重み（model.safetensors、9.09 GB）とPython推論コードが含まれる。モデルカードにはQ8およびQ4のGGUF配布先も案内されている。重み・文書・SenseNova推論コードのライセンスはApache-2.0。第三者コンポーネントには個別ライセンスが適用される。

## 実行条件

- モデルカードの手順はuvとPython 3.12を使い、リポジトリ内でuv sync --lockedを実行して依存関係を用意する。BF16版の例ではpython inference.py --model . --input examples/en/email.jsonで実行する。既定のコンテキスト長は256Kトークンで、メモリ不足時は入力を短くするか画像サイズを下げるよう案内されている。実際に必要なGPU/VRAMなどのハードウェア条件はモデルカード本文で確定できなかった。

対応言語: モデルカードに記載された主な対応言語は中国語と英語。（出典: https://huggingface.co/sensenova/SenseNova-Decision-4B）
日本語対応: モデルカードは主な対応言語を中国語と英語と記載している。日本語の対応可否は明記されておらず、この資料からは確認できない。（出典: https://huggingface.co/sensenova/SenseNova-Decision-4B）

## 使い方

- モデルカードの例では入力JSONにstateとquestionsを指定し、inference.pyへ渡す。画像はPNG/JPEGをassetsに置いて参照し、動画も別途入力例がある。文章・画像・動画は対応するタスクで使えるが、画像と動画を同じリクエストに同時指定できない。choiceでは候補を明示し、曖昧な指示や似た候補が結果に影響しうる。高い予測確率も正解を保証しないため、必要に応じてunknown/該当なし候補を含め、用途別データで評価するよう配布者は説明している。

## 変更履歴

- 2026-12-25: 初回登録
