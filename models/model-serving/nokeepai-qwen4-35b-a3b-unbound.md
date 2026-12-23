---
name: "Qwen4-35B-A3B-Unbound"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound"
model: "nokeepai/Qwen4-35B-A3B-Unbound"
license: "apache-2.0"
downloads: 8568
likes: 504
created: "2026-12-05"
updated: "2026-12-22"
flags: ["low-quality", "unverified"]
risk_notes: "モデルカードは、このモデルが有害な依頼にも応答し、安全層を追加していないと明記しています。エンドユーザーに直接公開する場合や外部ツールに接続する場合は、独立したモデレーション等を設けるよう注意しています。ベンチマークと性能値は配布者自身の報告です。 READMEのベンチマーク、性能値、実行検証は配布者の報告です。独立再現は確認していません。NOTICEにはホスト型サービスでの帰属表示に関する記載があり、READMEの「kindly appreciate attribution」とする説明とは表現が異なります。再配布やサービス提供時はLICENSE本文とNOTICEを確認してください。ページ表示とAPIでlikesが異なり、ページ表示は504、APIは503でした。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135672015017132179"]
fetched_at: "2026-12-23T23:39:45Z"
---

# Qwen4-35B-A3B-Unbound

## 出来ること

- 配布者は、テキスト生成、画像を含む入力、コーディング、ツール呼び出し、創作などに使えるQwen4ベースのMoEモデルとして説明しています。モデルページにはTransformersのpipeline例、vLLM/SGLangでのOpenAI互換サーバー起動例、Docker Model Runnerでの起動例があります。機能・用途やベンチマーク値は配布者の記載です。

## 目的・背景

- 配布者は、ベースモデルの応答傾向や多言語出力を調整する目的で独自の重み編集・事後学習を行ったと説明しています。編集アルゴリズム、学習レシピ、コード、データセットの詳細は公開されていないとしています。

## 収録ファイル

- 対象リポジトリにはBF16 safetensorsの重み、設定・tokenizer関連ファイル、LICENSE、NOTICE、README、チェックサム一覧があります。READMEはGGUF等の別配布形式も案内していますが、ここで扱う対象はこのBF16モデルページです。

## 実行条件

- README記載の例では、BF16をvLLMで動かす構成として2台の80 GB GPUまたはH200/B200 1台を示しています。GGUFのQ4_K_M例は24 GB GPUとCPU PLEオフロード、Apple Silicon例はmlx-vlm 4-bitを案内しています。これらは配布者が示す目安で、実機動作は独立確認していません。

対応言語: モデルカードの言語メタデータは英語、中国語、多言語です。READMEの配布者評価表に複数言語の結果がありますが、言語全般の品質保証を示すものではありません。（出典: https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound）
日本語対応: 日本語はREADMEの配布者評価対象に含まれています。記載された結果は配布者による評価であり、日本語対応品質の独立確認や保証ではありません。（出典: https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound）

## 使い方

- READMEのvLLM例は `vllm serve "nokeepai/Qwen4-35B-A3B-Unbound"` で起動し、OpenAI互換エンドポイントに接続します。Transformersでは `pipeline("image-text-to-text", model="nokeepai/Qwen4-35B-A3B-Unbound")` の例があります。GPU指定、llama.cpp、mlx-vlmの手順はモデルカードのQuickstartを参照してください。

## 変更履歴

- 2026-12-23: 初回登録
