---
name: "Reason2Vec-4B"
genre: "rag"
url: "https://huggingface.co/DataScience-UIBK/Reason2Vec-4B"
model: "DataScience-UIBK/Reason2Vec-4B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "対象モデルカードをWeb取得できず、GGUF版の有無と対象モデル固有の利用条件は確認できていない。公式READMEのBRIGHT数値は著者らの評価報告であり、独立した再測定ではない。"
downloads: 26
likes: 1
created: "2026-12-29"
updated: "2026-12-29"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/rS_alonewolf/status/2138625217832607853"]
fetched_at: "2027-01-01T00:34:39Z"
---

# Reason2Vec-4B

## 出来ること

- 検索クエリと文書をベクトル化し、類似度で関連文書を順位付けする。公式READMEの例では、クエリにタスク指示を付け、正規化した最終トークン表現を使う。READMEは、BRIGHTで44.5 nDCG@10を得たと著者らが報告している。

## 目的・背景

- 推論を要する検索で、関連文書が質問と表面的な語を共有しない場合に、LLMの推論を検索時に毎回生成する代わりに、学習時の推論テキストを教師信号として利用する。公式説明によると、推論テキストを読む教師モデルの順位付けを、元クエリの単一ベクトルが再現するよう学習する。

## 収録ファイル

- Hugging Faceの対象モデル配布ファイル一覧を確認できなかったため、収録ファイルおよびGGUF版の有無は未確認。

## 実行条件

- 公式READMEのQuick startはPython、PyTorch、Transformersを使い、bfloat16でモデルを読み込みCUDA GPUへ配置する例を掲載。長さ8192までの入力例がある。READMEの再現手順ではPython 3.10、PyTorch 2.6.0、requirements.txtを指定し、論文評価の再現には4基または8基のH100 GPUを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例ではAutoTokenizerとAutoModelでモデルを読み込み、tokenizer.padding_sideをleftに設定。クエリは `Instruct: {task}\n Query: {query}` の形にし、クエリと文書を符号化して最終トークン表現をL2正規化し、クエリと文書ベクトルの内積で順位付けする。FlagEmbeddingを使う例もある。

## 変更履歴

- 2027-01-01: 初回登録
