---
name: "ComfyUI Dataset Workstation"
genre: "image-gen"
url: "https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation"
repo: "Pipe5linger/ComfyUI-Dataset-Workstation"
license: "MIT"
stars: 23
language: "Python"
created: "2026-08-20"
updated: "2026-12-28"
forks: 3
open_issues: 0
commits_30d: 60
commit_cadence: "daily"
commits_90d: 75
size_kb: 425765
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値や品質評価は作者による報告で、独立した検証は確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2129887225047396568"]
fetched_at: "2027-01-02T10:52:02.722141+00:00"
---

# ComfyUI Dataset Workstation

## 出来ること

- ComfyUI上でキャラクター画像を生成し、顔の類似度や画質条件による選別、学習用キャプションの作成を行うLoRA用データセット作成支援ツールです。READMEには65スロットのポーズ・衣装マトリクス、生成不足分の補充、画像キューの管理などが記載されています。LoRAの学習自体は別途必要です。

## 目的・背景

- キャラクターの一貫性を保ったLoRA学習用データセットを、生成・キュレーション・キャプション付けに分けて準備するためのComfyUIカスタムノード群とキュレーションスタジオです。

## 依存関係

- ComfyUIのカスタムノードとして利用します。READMEには、InsightFaceによる顔類似度評価や、任意のOllama連携などが記載されています。

## 実行条件

- READMEのバッジにはPython 3.10以降とあります。ComfyUI上で使う構成で、キュレーションスタジオの起動例として `python run_studio.py` が示されています。OS別の詳細要件は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の8ノード構成から、出力先とキャラクタープロフィールを設定し、65ポーズマトリクスでプロンプト・画像を生成します。生体類似度・画質の選別ゲートで候補を絞り、キュレーションスタジオで確認してキャプションを整えます。最初に正面・側面・全身など少数ずつ試し、顔の同一性が崩れないことを確認してから生成量を増やす手順は、投稿者が推奨する運用例です。

## 変更履歴

- 2027-01-02: 初回登録
