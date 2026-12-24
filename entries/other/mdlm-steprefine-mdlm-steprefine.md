---
name: "StepRefine: Step-Aware Diffusion Decoding"
genre: "other"
url: "https://github.com/mdlm-steprefine/mdlm-steprefine"
repo: "mdlm-steprefine/mdlm-steprefine"
license: "MIT"
stars: 51
language: "Python"
created: "2026-10-14"
updated: "2026-11-16"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 6232
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: identityで確認されたcanonical repositoryはmdlm-steprefine/mdlm-steprefineだが、READMEのインストール手順はWzhjerry/StepRefineをcloneするよう指定しており、両者の関係はREADMEから確定できない。 READMEのインストール手順は https://github.com/Wzhjerry/StepRefine をcloneするよう記載しています。identityで確認した https://github.com/mdlm-steprefine/mdlm-steprefine との関係はREADMEから確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123076263371759735"]
fetched_at: "2026-12-24T06:07:36.617201+00:00"
---

# StepRefine: Step-Aware Diffusion Decoding

## 出来ること

- READMEでは、LLaDA-V、LLaDA-o、Dream-VL、LaViDa向けに、デノイズ中のマスク位置のエントロピー変化からspikeを検出し、そのステップで確率重み付き埋め込みを使ったlatent refinementを行う学習不要のデコード手法と説明されています。README記載の手順では、データセット推論またはPython APIから実行でき、refinementイベントの記録やbaselineとの比較も行えます。

## 目的・背景

- READMEは、マルチモーダル拡散言語モデルのmasked tokenの平均エントロピーはデノイズに伴い一般に下がる一方、局所的な急上昇が幻覚トークンと関連すると説明しています。StepRefineは、その局所変化を検出して候補の意味表現を複数回精錬し、トークンを確定する前に視覚・テキスト文脈と相互作用させる設計です。幻覚抑制の説明はREADMEの主張です。

## 依存関係

- README記載のテスト環境はPython 3.11、PyTorch 2.7.1 + CUDA 12.8、Transformers 4.55.0です。LLaDA-oのみflash-attn 2.8.3を追加でインストールする手順があります。各backboneにcheckpointが必要で、Dream-VL以外はupstream source codeも必要とされています。

## 実行条件

- READMEでは4つのbackbone（LLaDA-V、LLaDA-o、Dream-VL、LaViDa）を挙げています。checkpointやupstreamコードの指定方法、LLaDA-Vでのモデル読み込み例、JSONLまたはJSON配列のデータ形式、run.pyによる推論例を掲載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、依存関係をインストールし、backboneに必要なcheckpointとupstreamコードを用意した後、`python run.py --backbone llada-v --model-path checkpoints/LLaDA-V --upstream-path ../LLaDA-V/train --vision-tower checkpoints/siglip2-so400m-patch14-384 --data examples/demo.json --output outputs/steprefine.jsonl` を実行します。設定値は `--window`、`--k`、`--max-refines`、`--max-rounds` などで指定できます。READMEのcloneコマンドはidentityのcanonical URLとは別のURLを指しています。

## 変更履歴

- 2026-12-24: 初回登録
