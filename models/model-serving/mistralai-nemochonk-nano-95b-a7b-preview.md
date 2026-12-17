---
name: "Mistral 5 Nano Preview (NemoChonk 95B)"
genre: "model-serving"
url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview"
model: "mistralai/NemoChonk-Nano-95B-A7B-Preview"
license: "other"
downloads: 0
likes: 703
created: "2026-12-16"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "モデルカード記載の性能・対応ハードウェア・ベンチマークは提供者の説明。独立した実行・再現性は確認していない。投稿者によるQwen4とのAttention方式およびKVキャッシュ使用量の比較は一次資料で確認できず、比較条件も不明。ライセンスはHugging Faceのメタデータで「other」、モデルカード上の名称は「Mistral 5 Ecosystem Open-Weight License」。利用条件の詳細はLICENSE.mdを確認すること。"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/jyohukuchan/status/2133602978028544196"]
fetched_at: "2026-12-17T23:18:34Z"
---

# Mistral 5 Nano Preview (NemoChonk 95B)

## 出来ること

- モデルカードでは、95.2B総パラメータ・6.7BアクティブパラメータのMoEモデルで、テキストと画像を入力しテキストを出力すると説明されている。コンテキスト長は最大1Mトークン、推論 effort は low / high / max。開発元はチャット、コード生成、要約、翻訳、長文・agentic workflowなどを用途例として挙げている。

## 目的・背景

- MistralがNVIDIAとNemotron Coalitionを通じて共同事前学習したと説明するプレビュー版。小規模なアクティブパラメータ数と単一GPUでの提供を特徴として掲げている。性能・用途の説明はモデル提供者の記載。

## 収録ファイル

- Hugging Face上の公式モデルリポジトリにモデルファイルとREADMEがある。リポジトリの個々のファイル内容・完全性は調査していない。

## 実行条件

- モデルカード記載の要件はH100またはH200 1基（FP8）。推奨経路としてMistral管理のvLLM forkを案内し、READMEにBlackwell向けソースビルド、Blackwell/Hopper向け事前ビルド、vLLMサーバー起動の手順がある。指定コマンドは最大コンテキスト長1048576、Mistral tokenizer/config/load format、3-token MTP speculative decodingを設定する。実際の動作は未検証。

対応言語: モデルカードのメタデータには49言語が列挙されている。本文では翻訳用途として「roughly 50 supported languages」と記載。機能・モデル設定ごとの対応範囲は本文からは特定できない。（出典: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/README.md）
日本語対応: メタデータ上、日本語（ja）が列挙されている。これはメタデータでの言語表記の確認であり、機能別の日本語性能を実測したものではない。（出典: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/README.md）

## 使い方

- モデルカード掲載例では、公式リポジトリを取得して依存関係をインストール後、`vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview --tokenizer-mode mistral --config-format mistral --load-format mistral --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}' --reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice --max-model-len 1048576` で起動する。推奨サンプリング値はtemperature=1.0、top_p=1.0、min_p=0.005。詳細なビルド条件・API例は公式READMEを参照。

## 変更履歴

- 2026-12-17: 初回登録
