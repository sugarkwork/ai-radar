---
name: "SOV-Transcribe-1-DFlash"
genre: "model-serving"
url: "https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1-DFlash"
model: "salesforce-sovereign-intelligence/SOV-Transcribe-1-DFlash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。記載した機能・速度・実行条件は配布元の説明に基づき、独立した実機検証は未実施。速度向上はワークロードに依存し、短い音声や長時間音声では小さくなるとされる。vLLM利用時の96 GB GPUに関する記述は起動時メモリプロファイリングの条件であり、他の環境での必要メモリや実用性は未確認。主モデルの対応言語一覧に日本語は記載されていないが、日本語非対応とは確認できない。"
downloads: 389
likes: 1
created: "2026-11-10"
updated: "2026-11-11"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/ai_hakase_/status/2121786525830529508"]
fetched_at: "2026-12-17T02:48:17.741977+00:00"
---

# SOV-Transcribe-1-DFlash

## 出来ること

- SOV-Transcribe-1の投機的デコーディングで、主モデルが検証する複数トークンを提案するドラフトモデル。単体では音声を文字起こしできない。配布元は、精度は通常の実行ごとの変動範囲内で、逐次1リクエストの処理ではワークロードに応じて約2〜3倍の速度向上を説明している。

## 目的・背景

- SOV-Transcribe-1の文字起こし推論を補助する目的のモデル。SOV-Transcribe-1とのみ動作すると配布元が説明している。

## 収録ファイル

- 配布元のモデルカードでは、430Mパラメータ、5層のDFlash drafter、BF16、ドラフト長15トークンと記載。

## 実行条件

- SOV-Transcribe-1との併用が必要。配布元はvLLMとTransformersの手順を掲載している。vLLMでは主モデルのモデルカードが案内するプラグインを使い、ネイティブ対応が公開されるまでの構成として説明。vLLMの例では`--max-num-seqs 64`を指定し、96 GB GPUでの起動時メモリプロファイリングを抑えるとしている。

対応言語: 主モデルSOV-Transcribe-1は英語、フランス語、ドイツ語、スペイン語、イタリア語、ポルトガル語、オランダ語を対応言語として掲載。DFlash自身の対応言語や日本語対応は明記されていない。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- vLLMではSOV-Transcribe-1の起動設定に`--speculative-config '{"method": "dflash", "model": "salesforce-sovereign-intelligence/SOV-Transcribe-1-DFlash", "num_speculative_tokens": 15}' --max-num-seqs 64`を追加する。Transformersではドラフトモデルを`AutoModel.from_pretrained("salesforce-sovereign-intelligence/SOV-Transcribe-1-DFlash", trust_remote_code=True, dtype=model.dtype, device_map=model.device)`で読み込み、主モデルの`generate`に`assistant_model=draft`を渡す。実際の入出力準備や必要なプラグイン等は主モデルカードを参照。

## 変更履歴

- 2026-12-17: 初回登録
