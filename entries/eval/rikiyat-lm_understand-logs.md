---
name: "Logs: LLMs can understand and write neural network weights"
genre: "eval"
url: "https://github.com/RikiyaT/lm_understand-logs"
flags: ["unverified"]
risk_notes: "GitHub API上のlicenseはunknown。READMEではログ・データ・ネットワークをCC BY 4.0、スクリプトをMITと記載している。 GitHub APIでライセンスを確認できていません。"
repo: "RikiyaT/lm_understand-logs"
stars: 1308
forks: 172
open_issues: 11
size_kb: 138603
language: "Python"
created: "2026-10-29"
updated: "2026-10-29"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/support_huihui/status/2117441689250124287"]
fetched_at: "2026-11-29T09:20:19.784037+00:00"
---

# Logs: LLMs can understand and write neural network weights

## 出来ること

- ブログ記事「Sparks of Weight Space Programming: LLMs can understand and write neural network weights」で報告された実験の記録を確認できる。READMEによると、各実験にはモデルに送った内容、モデルの返答、実行コードと出力、評価資料、読み書きしたネットワークが含まれる。実験ごとのREADMEで、記事中の表・行とファイル内の数値の対応を確認できる。

## 目的・背景

- READMEは、このリポジトリを上記ブログ記事で報告された実験の完全なログとして説明している。記事で報告された実行のみを収録し、初期のプロンプト版による試行は含めていない。

## 依存関係

- READMEでは、実験3・6・7・8でPythonコードを独自のサンドボックスで実行したと説明している。サンドボックスはbubblewrapを使い、ネットワーク接続を無効化し、実行時間制限を設けたと記載されている。実験ごとの詳細な依存関係は各実験READMEを参照。

## 実行条件

- READMEによると、各ターンはCodex CLIの1回の呼び出しで、モデルと推論 effort は呼び出しごとに指定された。全1,125ターンは、イベントストリームを監査した結果、ツールなしと記録されている。実験3・6・7・8では、モデルが書いたPythonブロックを独自サンドボックスで実行し、その出力を次のメッセージとして返した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 記録内容を調べるには、対象実験のフォルダを開き、そのREADMEでブログ記事の表・行と該当ファイルの対応を確認する。各ターンの記録はprompt.txt、events.jsonl、answer.md等、サンドボックス実行はtool_calls.jsonl、評価はeval/、ネットワークはnetworks/に収録される場合がある。READMEの説明上、これらは実験記録の閲覧手順であり、リポジトリ全体の実験を再実行する手順ではない。

## 変更履歴

- 2026-12-04: 初回登録
