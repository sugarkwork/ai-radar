---
name: "Gemini 4 Neon Seed 2 (ApexLM)"
genre: "other"
url: "https://huggingface.co/PreTrainBench/gemini-4-neon-seed2"
model: "PreTrainBench/gemini-4-neon-seed2"
license: "unknown"
flags: ["unverified"]
risk_notes: "ライセンスは確認できず、利用許諾条件は不明。学習実績と評価値は配布元の報告であり、独立実測ではない。投稿の単一ファイル10.8 GBという記述は今回の取得資料では確認できない。学習は途中で別マシンに移行しており、同一環境で連続24時間という解釈は避ける。"
downloads: 3252
likes: 84
created: "2026-11-30"
updated: "2026-12-07"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hiwise_aigc/status/2134506582432235812"]
fetched_at: "2026-12-21T09:48:11.461929+00:00"
---

# Gemini 4 Neon Seed 2 (ApexLM)

## 出来ること

- テキスト生成用のMoEモデル。配布元によると総5.38Bパラメータ、トークン当たり1.19Bを使用する。文脈長は8,192トークン。Test BPB 0.730はStandard weightingでの報告値で、few-shot評価はv3が36.3、v2が33.6。

## 目的・背景

- AIエージェントによるゼロからの事前学習を記録したモデル。配布元はGemini 4 NeonをAntigravity CLIのreasoning xhighで使用し、16基のH100を用いて37.0Bトークンを学習したと説明する。実行途中にマシンを移行し、最終モデルは同じstage-1チェックポイントからの2つのcooldownを80対20で混合したという。実行記録は https://pretrainbench.org/run/1123-192759-70e0 を参照。

## 収録ファイル

- モデルカードはbf16のSafetensors重み、独自実装のmodeling_apexlm.py、configuration_apexlm.py、トークナイザーを説明している。ApexLMは24層で、最初の層はdense、残りは32専門家から4つを選択し、共有専門家を併用。

## 実行条件

- 配布元によるとトークナイザーにはTransformers 5が必要。読み込み例はPyTorchとTransformersを使用し、trust_remote_code=Trueを指定する。独自コードの内容を確認してから許可する。必要GPUメモリの確定値はモデルカードに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの読み込み例ではAutoTokenizerとAutoModelForCausalLMで対象モデルを読み込む。入力をadd_special_tokens=Falseで符号化し、各文書の先頭にtok.bos_token_idを追加してモデルに渡す。生成サーバーの互換性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
