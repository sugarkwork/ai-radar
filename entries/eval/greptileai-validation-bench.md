---
name: "Validation Bench"
genre: "eval"
url: "https://github.com/greptileai/validation-bench"
repo: "greptileai/validation-bench"
license: "Apache-2.0"
stars: 5
language: "JavaScript"
created: "2026-12-22"
updated: "2026-12-23"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2127
archived: false
flags: ["unverified"]
risk_notes: "評価データは2026年7月1日〜10月22日にマージされたPRで構成され、公開GitHub上のPRや修正への事前露出可能性がある。READMEはClaude Sonnet 5.6とOpus 5.6の結果を別掲すると説明している。評価を再実行する場合はPython 3.12以降、Harbor 0.30、コンテナ環境、採点器用のANTHROPIC_API_KEYが必要で、評価対象レビューアーには各自のAPIキーが必要。ベンチマークデータ等にはコードと異なるCC BY 4.0が適用される。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135922584474784043"]
fetched_at: "2026-12-24T04:18:46.770330+00:00"
---

# Validation Bench

## 出来ること

- AIコードレビューのバグ検出性能を、ラベル付きPRで評価できる。v0.1は36のオープンソースリポジトリから選んだ168件のPRと、導入された1,046件のバグを収録し、タスク、採点器、評価スクリプトを含む。READMEによると、評価結果は再現用ハーネスで測定し、レビューアーの出力から再現率、採点済み適合率、F1を算出する。

## 目的・背景

- PRを統合する際にAIコードレビューがどの程度バグを見つけるかを測るための公開ベンチマーク。各PRには少なくとも1件のP0またはP1バグがあり、レビュー中のエージェントからはGitHubへアクセスできない構成としている。Greptileが開発者かつ評価対象の一つであるため、Greptileだけが報告した4件を除外したとREADMEに記載されている。

## 依存関係

- README記載の評価実行にはPython 3.12以降、Harbor 0.30、Dockerなどのコンテナ環境が必要。採点器にはANTHROPIC_API_KEY、評価する各レビューアーにはそれぞれのAPIキーが必要。ハーネスとjudgeはpip install ./harness ./judgeで導入する。

## 実行条件

- READMEは、HarborでローカルまたはHarbor対応環境を使い、タスクごとにPRの正確なコミットから環境を構築すると説明している。全PR評価の例では各PRを3回実行し、8試行ずつ処理する。Pythonが古い場合、harbor==0.30.0の配布版をpipが見つけられないことがある。ベンチマークの版ごとに正解データが固定され、版をまたいだスコア比較はできない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.12以降の仮想環境を作成し、READMEの手順に従ってpip install ./harness ./judgeを実行する。採点器とレビューアーに必要なAPIキーを設定した後、README記載のharbor runコマンドでまず単一PRを実行できる。レビューアーは指示を読み、/appのコードをレビューし、指定スキーマのcommentsを含む/logs/artifacts/review.jsonを出力する。次にvalidation-bench-judgeで採点する。

## 変更履歴

- 2026-12-24: 初回登録
