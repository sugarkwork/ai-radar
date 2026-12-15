---
name: "MiniCPM5-15B-A2.5B"
genre: "agent-framework"
url: "https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B"
model: "openbmb/MiniCPM5-15B-A2.5B"
license: "apache-2.0"
downloads: 55167
likes: 1370
created: "2026-11-18"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "端末上での動作やエージェント・数学推論の実用性は独立検証していない。必要なメモリ・GPUなどの具体的なハードウェア要件は、確認したREADME箇所に明記がない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:22:54.334277+00:00"
---

# MiniCPM5-15B-A2.5B

## 出来ること

- 公式モデルカードでは、総パラメータ15B・活性化パラメータ2.5Bの疎MoE型テキスト生成モデルと説明され、ローカル端末での一般作業、コーディング、ツール利用、複雑な推論を用途として挙げています。ハイブリッド思考モード、長文脈、単一ターンでの並列複数ツール呼び出し、複数ターンのエージェント作業にも対応すると開発者は説明しています。これらは公式説明であり、個別環境での性能を独立に測定した結果ではありません。

## 目的・背景

- 開発者は、限られた計算資源で動くオンデバイスエージェントを目的として開発したと説明しています。モデルカード掲載の評価では、比較対象のMoEベースライン36ベンチマーク中22件で首位と報告されています。ベンチマーク結果は開発者による報告です。

## 収録ファイル

- 公式リポジトリはBF16の最終版を配布し、別リポジトリとしてSFT版、Midtrain版、Base版、GGUF、GPTQ 4bit、Apple Silicon向けMLX 4bit、DSpark補助モデルなどを案内しています。この候補の対象は指定されたMiniCPM5-15B-A2.5Bリポジトリです。

## 実行条件

- 公式README記載のTransformers手順では Transformers 5.25.0以上、accelerate、torchを使用します。READMEはvLLM 0.35.0以上にも対応するとし、vLLMサーバーの起動例を掲載しています。必要なGPUメモリ等はハードウェアと設定に依存し、READMEの確認範囲では具体的な最低要件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersで試す場合は `pip install -U "transformers>=5.25.0" accelerate torch` の後、`AutoTokenizer.from_pretrained("openbmb/MiniCPM5-15B-A2.5B")` と `AutoModelForCausalLM.from_pretrained(..., dtype="auto", device_map="auto")` でロードし、`tokenizer.apply_chat_template(...)` で入力を整形して `model.generate(...)` を実行する手順が公式READMEにあります。vLLMでは `uv pip install -U "vllm>=0.35.0" --torch-backend=auto` に続き、`vllm serve openbmb/MiniCPM5-15B-A2.5B --served-model-name MiniCPM5-15B-A2.5B --port 8000` でOpenAI互換サーバーを起動できます。READMEにはツール呼び出し用のvLLM引数例もあります。記載手順は出典の説明であり、この環境で実行確認したものではありません。

## 変更履歴

- 2026-12-15: 初回登録
