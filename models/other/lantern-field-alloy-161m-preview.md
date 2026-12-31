---
name: "Alloy-161M-Preview"
genre: "other"
url: "https://huggingface.co/Lantern-Field/Alloy-161M-Preview"
model: "Lantern-Field/Alloy-161M-Preview"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "対象モデルカードを直接取得できず、カード内のチャットテンプレート例と対象版固有の推論条件は確認できていない。以下の手順・条件は公式リポジトリREADMEに記載された内容。"
downloads: 150
likes: 0
created: "2026-12-26"
updated: "2026-12-28"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138252271599112390"]
fetched_at: "2026-12-31T12:29:33.006678+00:00"
---

# Alloy-161M-Preview

## 出来ること

- 161M構成の言語モデル重み。公式READMEはBaseチェックポイントの後にSFTv5で教師ありターゲットとリプレイ学習を追加したモデルとして対象Previewを挙げている。READMEには、公開重みをTransformers形式へexportして生成する例もある。

## 目的・背景

- 再帰型言語モデルのアーキテクチャを学習・変更し、Hugging Face Transformers向けにexportするための実装とチェックポイント。READMEによれば、リポジトリの独立学習例は公開済みモデルと同じ学習条件やスコアを再現する保証はない。

## 収録ファイル

- 対象モデルの重みはHugging Faceモデルページに掲載。関連する公式GitHubリポジトリにはモデル実装、67M/161Mの設定、学習・データ準備・export・samplingスクリプト、portable推論コード、テスト、requirements.txt、Apache-2.0 LICENSEがある。

## 実行条件

- 公式リポジトリの学習手順はPython 3.11以上、PyTorch 2.6以上、NumPy 1.26以上、tokenizers 0.22系、safetensors 0.5以上。NVIDIA GPUでTritonを使う場合はLinuxとCUDA版PyTorch、および対応するTritonパッケージが必要とREADMEに記載。CPU経路は標準PyTorch演算を使う。Transformersでexportを読む例はTransformers 4.57.6を指定している。対象モデルカード固有の推論環境は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README掲載のexport済みモデル推論例は、AutoTokenizer.from_pretrained(path)でtokenizerを読み、AutoModelForCausalLM.from_pretrained(path, trust_remote_code=True).eval()でモデルをロードし、tokenizerで入力を符号化してmodel.generateで生成する手順。READMEはportable内のPythonファイルを有効化前に確認するよう記載。学習例は仮想環境でrequirements.txtを導入し、train.pyに設定JSONとデータ、device等を指定する。

## 変更履歴

- 2026-12-31: 初回登録
