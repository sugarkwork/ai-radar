---
name: "Tencent Hy-MT2-1.8B"
genre: "other"
url: "https://huggingface.co/tencent/Hy-MT2-1.8B"
model: "tencent/Hy-MT2-1.8B"
license: "apache-2.0"
downloads: 16878
likes: 471
created: "2026-05-11"
updated: "2026-12-01"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2137792152315068599"]
fetched_at: "2027-01-01T14:43:31Z"
---

# Tencent Hy-MT2-1.8B

## 出来ること

- Tencentのモデルカードでは、Hy-MT2を複雑な実利用場面向けの多言語翻訳モデル群と説明している。この1.8Bモデルは翻訳指示に従い、用語や文体の指定、区切り記号の保持、構造化データ内の表示テキスト翻訳などの指示例が掲載されている。性能比較や量子化による速度・容量の効果は配布者の説明であり、ここでは独立検証済みとは扱わない。

## 目的・背景

- Tencentは、実利用上の複雑な翻訳課題に対応するHy-MT2シリーズの軽量モデルとして本モデルを公開している。モデルカードには1.8B、7B、30B-A3Bの系列が記載されている。

## 収録ファイル

- Hugging Face上の`tencent/Hy-MT2-1.8B`モデル配布物。配布ページにはモデルファイルとREADME（モデルカード）がある。

## 実行条件

- モデルカードのTransformers手順は`transformers>=5.6.0`、PyTorch、`AutoTokenizer`および`AutoModelForCausalLM`を使用し、`trust_remote_code=True`と`device_map="auto"`を指定する。例ではBF16を指定している。必要なメモリ量や対応ハードウェアの最低条件は明示されていない。

対応言語: モデルカードに掲載された対応言語は中国語、英語、フランス語、ポルトガル語、スペイン語、日本語、トルコ語、ロシア語、アラビア語、韓国語、タイ語、イタリア語、ドイツ語、ベトナム語、マレー語、インドネシア語、フィリピン語、ヒンディー語、繁体字中国語、ポーランド語、チェコ語、オランダ語、クメール語、ビルマ語、ペルシア語、グジャラート語、ウルドゥー語、テルグ語、マラーティー語、ヘブライ語、ベンガル語、タミル語、ウクライナ語、チベット語、カザフ語、モンゴル語、ウイグル語、広東語。（出典: https://huggingface.co/tencent/Hy-MT2-1.8B）
日本語対応: 日本語は対応言語一覧に含まれる。翻訳方向ごとの品質や機能差はこの一覧だけでは確認できない。（出典: https://huggingface.co/tencent/Hy-MT2-1.8B）

## 使い方

- モデルカードの例では、`AutoTokenizer.from_pretrained("tencent/Hy-MT2-1.8B", trust_remote_code=True)`と`AutoModelForCausalLM.from_pretrained(..., dtype=torch.bfloat16, device_map="auto", trust_remote_code=True)`で読み込み、チャットテンプレートに翻訳指示と入力文を渡して`model.generate`を実行する。1.8B向け推奨値としてtemperature 0.7、top_p 0.6、top_k 20、repetition_penalty 1.05、max_tokens 4096が記載されている。実装例は配布者による説明で、こちらで実行確認していない。

## 変更履歴

- 2027-01-01: 初回登録
