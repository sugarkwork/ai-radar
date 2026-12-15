---
name: "Sage-Evolve-35B"
genre: "model-serving"
url: "https://huggingface.co/internlm/Sage-Evolve-35B"
model: "internlm/Sage-Evolve-35B"
license: "mit"
downloads: 10629
likes: 49
created: "2026-12-03"
updated: "2026-12-08"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:17:15Z"
---

# Sage-Evolve-35B

## 出来ること

- InternLMのモデルカードは、Sage-Evolve-35BをSage Evolve 1.0の自動ポストトレーニング自己進化フレームワークで開発された35BパラメータのMoE言語モデルと説明しています。配布元のデプロイガイドには、LMDeploy、vLLM、SGLangを使った推論サーバーの起動例とOpenAI互換クライアントからのリクエスト例があります。これらは配布元が示す構成例で、ここでは実行・性能を独立検証していません。

## 目的・背景

- 投稿者は、複数のコーディングエージェントと学習基盤を組み合わせたSage Evolveによる推論モデルとして紹介しています。公式READMEはSage Evolveを、診断・計画・データ構築・学習・評価を反復する自動ポストトレーニングの枠組みと説明し、35Bモデルを13のテキストベンチマークで評価したと述べています。これはプロジェクト側の説明であり、独立した実測結果とは区別されます。

## 収録ファイル

- モデルカードにはSafetensors形式とMITライセンスの表示があります。デプロイガイドはモデルの重み形式をbfloat16と記載しています。

## 実行条件

- 配布元のデプロイガイドは、LMDeploy、vLLM、SGLangそれぞれについてテンソル並列サイズ2を指定した起動例を掲載し、LMDeployでは0.13.0以上を案内しています。必要なGPUメモリや実機での動作条件は、確認した資料からは確定できません。ガイド自身もコマンドを参照構成とし、フレームワークの更新状況とローカルでの検証を踏まえて調整するよう記載しています。

対応言語: モデルカードのタグは英語と中国語を示している。これが利用可能な自然言語の完全な一覧かは確認できない。（出典: https://huggingface.co/internlm/Sage-Evolve-35B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元のデプロイガイドにあるvLLMの基本例は、`vllm serve internlm/Sage-Evolve-35B --trust-remote-code --tensor-parallel-size 2 --reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_coder`でサーバーを起動します。起動後はOpenAI Python SDKで`base_url`をサーバーの`/v1`に指定してチャット補完を呼び出す例が掲載されています。MTP推測デコードや長文脈設定の例もあります。実行前に配布元ガイドと各フレームワークの現行仕様を確認してください。

## 変更履歴

- 2026-12-15: 初回登録
