---
name: "Spancast"
genre: "model-serving"
url: "https://github.com/Hoyant-Su/Spancast"
repo: "Hoyant-Su/Spancast"
license: "unknown"
stars: 3
language: "Python"
created: "2026-12-02"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3393
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135366000757387565"]
fetched_at: "2026-12-22T19:15:03.050550+00:00"
---

# Spancast

## 出来ること

- READMEでは、独立したドラフト語彙を使う非Transformer型ドラフトアーキテクチャで投機的デコーディングを行い、17のターゲットLLMに対応すると説明されています。また、vLLMとSGLang向けの外部プラグインを使うサービング方法と、単体の推論・評価手順が掲載されています。速度向上の数値はREADMEに記載された作者側の報告です。

## 目的・背景

- READMEは、コーディング用途を含むターゲットLLMの投機的デコーディング向けに、ターゲット固有のファインチューニングなしで使うドラフトアーキテクチャとして紹介しています。

## 依存関係

- README記載の導入例ではPythonパッケージの`spancast-serving`、vLLMまたはSGLangを利用します。単体評価では`requirements.txt`のインストールとRust製ツリービルダーのビルド手順が案内されています。

## 実行条件

- READMEのサービング例はvLLM 0.32以降のV2 runner、またはSGLang 1.0以降を対象としています。単体評価例ではチェックポイントとドラフトTokenizerを用意し、`run_inference.sh`を実行します。READMEはベンチマーク条件としてNVIDIA H100、bfloat16、batch size 1、最大長8192を記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サービング例では、まず`pip install spancast-serving`を実行し、続けてREADME記載のvLLMまたはSGLang起動コマンドにモデルとSpancastの設定を渡します。単体評価では`pip install -r requirements.txt`、`bash runtime/tree_host/build.sh`の後、Hugging FaceからチェックポイントとTokenizerを取得し、`bash run_inference.sh --model qwen3_8b --benchmark canitedit --checkpoint checkpoints/spancast_98m/step_72000.pt --tokenizer checkpoints/spancast_98m/drafter_tokenizer.json`を実行する例があります。

## 変更履歴

- 2026-12-22: 初回登録
