---
name: "PAN 2"
genre: "video-gen"
url: "https://huggingface.co/IFM/PAN2"
model: "IFM/PAN2"
license: "apache-2.0"
downloads: 944
likes: 220
created: "2026-10-07"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "Hugging FaceのページはDiffusersの簡単な実行例を掲載している一方、必要なGPUメモリなどの実行条件はこの確認範囲で特定できない。公式ブログの評価値や作例はIFMの報告であり、独立検証ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2120965603641188629"]
fetched_at: "2026-12-15T07:40:39.301293+00:00"
---

# PAN 2

## 出来ること

- IFMの説明では、現在の観測（任意の画像とテキスト）およびテキストで記述した行動を受け取り、その結果を最大20秒の動画としてシミュレートするworld model。概念的な次状態をLLMが時間情報付きテキストで記述し、潜在拡散モデルが動画潜在表現を生成、VAEが観測フレームに復元する構成と説明されている。

## 目的・背景

- IFMは、行動を実行する前に候補の結果をシミュレーションし、エージェントが計画を比較する用途を提示している。これは作者側の目的・説明であり、現実世界の結果を保証するものではない。

## 収録ファイル

- Hugging Faceのモデルリポジトリ。公式READMEでは、学習コードと推論コード、概念推論器のプロンプト等を公式GitHubリポジトリで案内している。

## 実行条件

- Hugging Face掲載のDiffusers例では、diffusers、transformers、accelerateをインストールし、DiffusionPipelineでIFM/PAN2を読み込む。例はdtype=torch.bfloat16、device_map="cuda"を指定し、コメントではApple端末の場合にmpsへ切り替えるよう案内している。必要メモリ等の詳細条件はこのページの例からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルページの例：`pip install -U diffusers transformers accelerate`。`from diffusers import DiffusionPipeline`で読み込み、`DiffusionPipeline.from_pretrained("IFM/PAN2", dtype=torch.bfloat16, device_map="cuda")`として、プロンプトを渡し`pipe(prompt).images[0]`で出力を得る。掲載例はテキスト入力で、コード上の出力変数名は`image`だが、モデルの説明およびREADME上の主な出力は動画シミュレーション。実行結果はここでは確認していない。

## 変更履歴

- 2026-12-15: 初回登録
