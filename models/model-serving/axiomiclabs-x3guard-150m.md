---
name: "X3Guard-150M"
genre: "model-serving"
url: "https://huggingface.co/AxiomicLabs/X3Guard-150M"
model: "AxiomicLabs/X3Guard-150M"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "日本語を含む言語別の対応範囲は明記されていない。カードでは評価対象を「主に英語」と説明している。性能値は作者の記載であり、ここでは独立検証していない。"
downloads: 155
likes: 21
created: "2026-11-13"
updated: "2026-11-14"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ai_hakase_/status/2122148910126784600"]
fetched_at: "2026-12-20T11:17:21.436949+00:00"
---

# X3Guard-150M

## 出来ること

- ユーザープロンプトを入力し、有害性スコア（harm_score）と、脱獄・プロンプトインジェクションなど敵対的な入力である可能性のスコア（adversarial_score）を別々に返す。出力には各スコアに加えてフラグ判定も含まれる。作者はカード上でベンチマーク結果を掲載しているが、これは作者による報告であり、運用環境での性能を保証するものではない。

## 目的・背景

- Axiomic LabsがGPT-X3-150Mをファインチューニングした、149Mパラメータのプロンプト判定モデル。カードによると、ストリーミング中の判定ではなく、完成したプロンプトを検査する。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式のモデルが掲載されている。カードのメタデータにライセンスApache-2.0とある。

## 実行条件

- カード掲載のPython例はPyTorch、Transformers、safetensors、tokenizersを使用し、torch>=2.10、transformers>=5.5.3,<6を指定している。GPU利用時はflash-linear-attentionを推奨し、未導入時は遅い経路にフォールバックすると説明されている。モデルのカスタムコードを使うためtrust_remote_code=Trueが必要。CPUまたはGPUで単件処理する場合、作者はONNX量子化版を推奨。最大入力長は1,024トークンで、超過時は先頭768・末尾255トークンを残して中間を落とす。日本語を含む言語別の対応範囲はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に沿って、torch、TransformersのAutoTokenizerとAutoModelForSequenceClassification、およびtransformers.dynamic_module_utils.get_class_from_dynamic_moduleを読み込む。model_idを「AxiomicLabs/X3Guard-150M」としてtokenizerとモデルをtrust_remote_code=Trueでロードし、CUDAが使える場合はcuda、それ以外はcpuに配置してeval()を呼ぶ。次にget_class_from_dynamic_module("inference.classify", model_id)でclassify関数を取得し、プロンプトのリストを渡す。既定はBalanced設定で、setting="strict"または"permissive"も指定できる。カードではclassifyがトークナイズ、長さ制限、バッチ処理を行い、既定batch_sizeは16と説明している。

## 変更履歴

- 2026-12-20: 初回登録
