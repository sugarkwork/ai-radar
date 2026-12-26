---
name: "Luxical-Two"
genre: "rag"
url: "https://huggingface.co/DatologyAI/luxical-two"
model: "DatologyAI/luxical-two"
license: "apache-2.0"
downloads: 400
likes: 15
created: "2026-11-23"
updated: "2026-12-14"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/LUMOSNET/status/2132450609294913958"]
fetched_at: "2026-12-26T17:16:11Z"
---

# Luxical-Two

## 出来ること

- 英語の文章、多言語のウェブテキスト、ソースコード、技術・数学文書から256次元の文書埋め込みを生成する。埋め込みは文書類似性の評価や、クラスタリング、重複排除などに利用できる。

## 目的・背景

- 作者は、4種類の埋め込み教師モデルで5億文書を蒸留して作成したモデルと説明している。作者記事の23コーパスを使った文書ペア照合評価ではRecall@10が0.49から0.73に上がったと報告されている。これは作者による評価報告であり、個別の利用環境での性能を示すものではない。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリでモデルカードとモデルファイルを公開。モデルカードではSafetensors形式、Apache-2.0ライセンスと表示されている。

## 実行条件

- モデルカード記載の条件は `luxical>=2.0.0`、CPython 3.11〜3.13、macOSまたはLinux。Hugging Face連携でCPU推論に対応する。読み込み時に同梱remote codeを信頼する設定が必要。

対応言語: モデルカードは英語の文章、多言語ウェブテキスト、ソースコード、技術・数学文書を対象として記載。作者記事は多言語の文章について150超の言語と説明している。個別言語ごとの性能はこの記載からは確認できない。（出典: https://www.datologyai.com/blog/luxical-two）
日本語対応: 日本語を個別に明示した対応情報は確認できない。多言語テキストへの対応は記載されているが、日本語での対応範囲・性能は不明。（出典: https://huggingface.co/DatologyAI/luxical-two）

## 使い方

- 公式例は `pip install "luxical>=2.0.0"` の後、Transformersの `AutoModel.from_pretrained("DatologyAI/luxical-two", trust_remote_code=True)` で読み込み、テキストを渡して `.embeddings` を取得する方法を示す。sentence-transformersとnative `luxical` APIの例も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
