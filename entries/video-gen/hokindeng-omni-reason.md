---
name: "Omni-Reason-1"
genre: "video-gen"
url: "https://github.com/hokindeng/omni-reason"
repo: "hokindeng/omni-reason"
license: "Apache-2.0"
stars: 695
language: "Python"
created: "2026-11-25"
updated: "2026-12-09"
forks: 27
open_issues: 3
commits_30d: 30
commit_cadence: "daily"
commits_90d: 31
size_kb: 127431
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値はプロジェクト側の評価報告であり、独立した再測定ではない。モデル重み、データ、ベンチマークは各配布元・コンポーネントのライセンス条件に従う。投稿文の「3066万組」はREADMEの「30.66 million sample pairs」と一致するが、GitHub自体にはデータ本体ではなく実装・ガイド・索引等が置かれる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132624678430843287"]
fetched_at: "2026-12-26T12:30:25.553792+00:00"
---

# Omni-Reason-1

## 出来ること

- 動画と指示を入力し、物体追跡、映像の復元・編集、視覚的制約の推論、目標指向の動作予測などの動画回答を生成する。外観や個体識別などの文脈が必要なタスクでは、別の参照素材を追加する入力方式もREADMEに記載されている。

## 目的・背景

- READMEによると、Omni-Reason-DataとOmni-Reason-Benchは共通の動画インターフェースで340種の視覚タスクを表現し、Omni-Reason-1はそのうち170種で学習する。README掲載のMain評価では、170種中101種を通過。各タスクの通過判定は、5評価サンプル中3つ以上が明示的に合格することと説明されている。これらの数値はプロジェクトの報告。

## 依存関係

- ローカルモデル実行はmodel/README.md、CUDA実行はmodel/cuda.md、Trainium実行はmodel/trainium.mdを参照。提供されたREADME抜粋には個別の依存パッケージ一覧がないため、ここでは特定しない。ブラウザまたはCLIからPlatformを利用する方法も案内されている。

## 実行条件

- READMEのPlatform CLI手順はPython 3.11以上の有効な環境を前提とし、ローカルモデルやGPUは不要。ローカルモデル実行にはNVIDIA GPUまたはAmazon Trainium向けの別ガイドが用意されているが、必要なハードウェア仕様は提供されたREADME抜粋だけでは特定できない。Platformは無料の非商用研究サービスと記載され、アカウント作成が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Platform CLIを使う場合、リポジトリルートで `python -m pip install omni-reason`、`omni-reason login` の順に実行し、`omni-reason tv2v "指示" --input 入力動画 --output answer.mp4` で生成する。READMEは例として同梱の `assets/examples/custom-colorization-cuda.mp4` を使うコマンドを掲載し、`--dry-run` はサインインせず入力を確認する用途と説明している。

## 変更履歴

- 2026-12-26: 初回登録
