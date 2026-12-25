---
name: "AntOmniEvo"
genre: "agent-framework"
url: "https://github.com/inclusionAI/AntOmniEvo"
repo: "inclusionAI/AntOmniEvo"
stars: 1232
forks: 124
open_issues: 1
size_kb: 46666
language: "Python"
created: "2026-09-15"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 75
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2133664061498032564"]
fetched_at: "2026-12-25T01:45:06.558390+00:00"
---

# AntOmniEvo

## 出来ること

- SKILL.md、プロンプト、ワークフロー設定、パイプラインコードなどを最適化対象として扱う。コーディングエージェントのProposerが失敗軌跡を読み、対象ファイルを編集する。フレームワークは候補の選択や予算管理、実行履歴の保存を担当する。最良候補のファイル一式と変更の根拠を取得できるとREADMEは説明している。

## 目的・背景

- システムの実行方法と評価基準を利用者が定義し、評価結果を基に設定やコードを反復改善する。対象システム自体にLLMが含まれる必要はない。改善幅や費用対効果は評価設計と対象に依存する。

## 依存関係

- READMEでは編集を担当するコーディングエージェントが必要とされる。利用者はSystem、Evaluator、学習・検証データ、TunableArtifactSchema、初期ファイルを用意する。具体的なパッケージ版や外部サービスの必須条件は添付READMEでは確認できない。

## 実行条件

- 対象をディレクトリ内のファイルとして表現でき、再現可能で比較的低コストな評価を繰り返せることが前提。Evaluatorは出力を0～1で採点する。READMEには実行OSやPythonの最低バージョンの記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象ファイルの構成をTunableArtifactSchemaで定義し、System、Evaluator、学習・検証データ、初期ファイルを準備する。docs/quickstart.mdを参照して実行を設定し、進化ループの終了後に最良候補と変更履歴を確認する。

## 変更履歴

- 2026-12-25: 初回登録
