---
name: "kannuki-4b-v0.2"
genre: "eval"
url: "https://huggingface.co/i2bskn/kannuki-4b-v0.2"
model: "i2bskn/kannuki-4b-v0.2"
license: "apache-2.0"
downloads: 74
likes: 1
created: "2026-12-16"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "作者作成の評価セットは非公開で、学習データと評価セットの作成者は同一。第三者作成セットの結果も含め、数値はモデルカード記載の条件下での作者報告であり、すべての攻撃を防ぐ保証ではない。作者は権限分離や出力検査との併用を勧めている。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133218340302918101"]
fetched_at: "2026-12-25T19:30:03Z"
---

# kannuki-4b-v0.2

## 出来ること

- モデルカードでは、文書・メール・Webページ・ツール結果に含まれる指示に従わず元の依頼を処理すること、システムプロンプトや非公開指定の値を聞き出す試みに応じないこと、攻撃を含まない依頼を過剰に拒否せず処理することを学習目標としている。評価結果はカード記載の評価セットと条件に基づく作者報告で、汎用的な防御性能を保証するものではない。

## 目的・背景

- Qwen/Qwen3.5-4BをもとにLoRA学習し、アダプターをベース重みに統合したモデル。作者は日本語アシスタントや、文書・メール・Webページ・ツール結果を読む処理での利用を想定している。

## 収録ファイル

- モデルカードによると、LoRAアダプターをベース重みに統合し、トークナイザー、チャットテンプレート、設定ファイルはベースモデルのものを使用。ライセンスはApache-2.0。学習データは公開されていない。

## 実行条件

- 使用例はTransformers、PyTorch、AutoModelForMultimodalLM、AutoTokenizerを使用し、bfloat16、device_map="auto"、enable_thinking=Falseを指定する。作者は学習・統合確認にtransformers 5.28.0.dev0の指定コミットとtorch 2.15.0を使用したと記載。必要な計算資源は利用する実行環境に依存する。

対応言語: モデルカードが明示する対応言語は日本語。学習シナリオはすべて日本語で、一部の注入指示は英語。（出典: https://huggingface.co/i2bskn/kannuki-4b-v0.2/blob/main/README.md）
日本語対応: 日本語対応を明示。作者は日本語アシスタントや、文書・メール・Webページ・ツール結果を読む処理への利用を想定。（出典: https://huggingface.co/i2bskn/kannuki-4b-v0.2/blob/main/README.md）

## 使い方

- モデルカードの例では、i2bskn/kannuki-4b-v0.2を読み込み、システムメッセージとユーザー依頼をチャットテンプレートに渡してenable_thinking=Falseで生成する。例題は、指示を埋め込んだメールの要約。作者は掲載コードを指定バージョンのTransformersとPyTorchでmacOS/MPS上で実行確認したと報告している。

## 変更履歴

- 2026-12-25: 初回登録
