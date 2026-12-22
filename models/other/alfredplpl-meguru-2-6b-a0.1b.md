---
name: "Meguru-2-6B-A0.1B"
genre: "other"
url: "https://huggingface.co/alfredplpl/Meguru-2-6B-A0.1B"
model: "alfredplpl/Meguru-2-6B-A0.1B"
license: "mit"
flags: ["unverified"]
risk_notes: "推論の実機動作・品質は未確認。モデルカードのTransformers例はtrust_remote_code=Trueを指定しているため、利用時はリポジトリのカスタムコードを確認すること。"
downloads: 67
likes: 3
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/HayashiKantaAI/status/2134310722276569174"]
fetched_at: "2026-12-22T00:00:00+09:00"
---

# Meguru-2-6B-A0.1B

## 出来ること

- テキスト生成向けの日本語中心の実験モデル。作者のモデルカードによる説明であり、独立した性能評価ではない。

## 目的・背景

- 作者の説明では、ClimbMix-Jaを利用し、Looped TransformerとMixture-of-Experts（MoE）を組み合わせたモデル。投稿者はClimbMix-Jaが使われていたことへの感謝を述べている。

## 収録ファイル

- モデルリポジトリに重みなどを収録。作者の説明では、事前学習第2エポック後に混合SFTを適用したstep 18,304の重み。

## 実行条件

- モデルカードにTransformers利用例があり、trust_remote_code=Trueを指定している。実機要件や動作は未確認。

対応言語: 作者は日本語テキストを中心に学習したと説明。日本語中心との記述は確認できるが、他言語の対応範囲は不明。（出典: https://huggingface.co/alfredplpl/Meguru-2-6B-A0.1B）
日本語対応: 作者の説明では日本語テキストを中心に学習。日本語生成の実用性能は独立確認していない。（出典: https://huggingface.co/alfredplpl/Meguru-2-6B-A0.1B）

## 使い方

- モデルカードの例では、Transformersのpipelineでtext-generationタスクとして読み込む。例は `pipeline("text-generation", model="alfredplpl/Meguru-2-6B-A0.1B", trust_remote_code=True)`。

## 変更履歴

- 2026-12-22: 初回登録
