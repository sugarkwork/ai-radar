---
name: "JetBrains Mellum2.1 Instruct"
genre: "coding-agent"
url: "https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Instruct"
model: "JetBrains/Mellum2.1-12B-A2.5B-Instruct"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ベンチマーク値はJetBrainsによる自己申告。独立した再測定結果は確認していない。"
downloads: 2697
likes: 27
created: "2026-11-13"
updated: "2026-11-19"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126239622787404098"]
fetched_at: "2027-01-01T08:15:49.952270+00:00"
---

# JetBrains Mellum2.1 Instruct

## 出来ること

- JetBrainsは、サブエージェント、ツールループ、小規模な修正、コードについての質問など、速い応答を要するエージェント作業向けの直接回答モデルとして説明している。12B総パラメータのMoEで、トークンごとの有効パラメータは2.5B。公式カード掲載の自己申告値はSWE-bench Verified 40.4%、WorkBench 38.0。

## 目的・背景

- Mellum2 Instructの後継で、Mellum2.1 Thinkingの直接回答版。JetBrainsによると、実リポジトリ内でシェル・ファイル操作を行い、隠しテストの成功に報酬を与える強化学習を含む。難しい推論・数学タスクではThinking版を推奨している。

## 収録ファイル

- 公式モデルリポジトリにはモデルカードとモデル配布ファイルがある。Hugging Faceのモデルカードから量子化版を参照できる。GGUF配布物は別リポジトリであり、この登録対象には含めない。

## 実行条件

- モデルカード記載のコンテキスト長は131,072トークン。Transformersではmellumアーキテクチャ対応の5.11.0以降が必要。vLLM、SGLang、Transformersなどの手順が掲載されている。必要なハードウェア容量の具体値はモデルカードで確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードにはTransformersのpipelineおよびAutoModelForCausalLM例、vLLMの起動例、OpenAI互換API呼び出し例がある。vLLMでツール呼び出しを有効化する例では、--enable-auto-tool-choice と --tool-call-parser hermes を指定する。

## 変更履歴

- 2027-01-01: 初回登録
