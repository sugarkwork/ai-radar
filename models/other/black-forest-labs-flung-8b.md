---
name: "FLUNG 8B"
genre: "other"
url: "https://huggingface.co/black-forest-labs/flung-8b"
model: "black-forest-labs/flung-8b"
license: "cc-by-nc-4.0"
flags: ["unverified"]
risk_notes: "公式モデルカードは商用利用および本番運用を想定しない研究用成果物と明記し、ライセンスをCC BY-NC 4.0としている。実際の利用・再現性は独立確認していない。"
downloads: 6858
likes: 643
created: "2026-12-04"
updated: "2026-12-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:21:42.338029+00:00"
---

# FLUNG 8B

## 出来ること

- 配布者の説明では、FLUNG 8Bは文章を128トークンのブロック単位で並列に更新しながら生成する、チャット向け言語フローモデル。配布者は既定設定で1回のforward passあたり4.8トークン、32ステップと早期停止を組み合わせた設定で最大6.5トークンと報告している。これは配布者の評価値であり、独立実測ではない。

## 目的・背景

- Black Forest Labsが公開した研究用モデルで、同社は約1兆トークンのオープンソースデータで学習したと説明している。モデルカードは商用利用および本番運用を想定しないとしている。

## 収録ファイル

- 公式配布ページにREADME、設定・生成・モデル実装のPythonファイル、トークナイザー関連ファイル、safetensors形式の重みが掲載されている。

## 実行条件

- モデルカードの使用例ではPyTorchとTransformersが必要で、Transformers 4.57.6でテストしたと記載。CUDAデバイスへの配置例が示されるが、必要メモリや対応する最小GPUは明記されていない。リモートコードを信頼して読み込む設定（trust_remote_code=True）を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のTransformers例：`import torch`、`from transformers import AutoModel, AutoTokenizer` とし、`repo = "black-forest-labs/flung-8b"` を指定。`AutoTokenizer.from_pretrained(repo, trust_remote_code=True)` と `AutoModel.from_pretrained(repo, trust_remote_code=True, dtype=torch.bfloat16).to("cuda").eval()` で読み込み、`messages = [{"role": "user", "content": "質問"}]` を作成して `model.generate_chat(messages, tokenizer)` を呼び出す。配布者の例では128トークンブロックごとに64ステップ、早期停止 n=4 を用いる。別途vLLM・SGLangの起動例も公式カードに掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
