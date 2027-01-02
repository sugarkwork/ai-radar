---
name: "SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model–Harness Co-Evolution"
genre: "article"
url: "https://huggingface.co/blog/sensenova/roborsi"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "実験結果は記事著者らの報告であり、独立した再現・実測は確認していない。実ロボットの結果は各タスク10試行で、一般的な信頼性を示すものではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126434550834253870"]
fetched_at: "2027-01-02T00:21:38.543229+00:00"
---

# SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model–Harness Co-Evolution

## テーマ

- SenseNova-RoboRSI-27Bで、Vision-Language-Action（VLA）の動作提案と、コードでグリッパー目標位置や動作を指定するCode as Policyを組み合わせるロボット操作手法を解説する記事。Harnessとモデルを反復改善する訓練方法、シミュレーションおよび実機での評価を扱う。

## 著者の主張

- 著者らは、失敗時の実行トレースを調べてHarnessの観測・操作ツールを改訂し、その改訂版で教師デモを収集して27Bモデルを教師あり微調整するサイクルを3回実施したと説明する。モデルはVLAの提案を確認して一部を実行したり、成功した把持を保ったままコードで位置を補正したりできるという。記事記載の著者らの評価では、RoboDojo（seed 0、layout 0）の平均進捗スコアはPreview再評価の10.0から34.7に上昇。Piperでの物体ピック・アンド・プレースは10試行中6回、Piper Xでのブロック積みは10試行中9回成功した。これらは記事著者らの報告値。

## 裏取り・注意点

- 記事本文が手法と評価条件の一次資料である。実行トレースの確認、Harness改訂、改訂ツールによるデモ収集、選別、学生モデルの教師あり微調整という手順を記載している。実機結果は各タスク10試行であり、独立再現や広範な信頼性を示す結果ではない。本文に記載の数値や機能は著者らの説明・報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model–Harness Co-Evolution](https://huggingface.co/blog/sensenova/roborsi)（SenseNova、Hugging Face Community Article、2026-11-25）。

## 変更履歴

- 2027-01-02: 初回登録
