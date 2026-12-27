---
name: "UniLab"
genre: "agent-framework"
url: "https://github.com/Motphys/UniLab"
repo: "Motphys/UniLab"
license: "unknown"
stars: 1032
language: "Python"
created: "2026-02-04"
updated: "2026-12-27"
forks: 123
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31349
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はライセンスをApache-2.0と主張していますが、対象リポジトリの公式READMEのライセンスバッジはMITNC-1.0を示しています。取得済みGitHub API情報のlicense値はunknownです。 投稿はApache-2.0としていますが、公式READMEのライセンスバッジはMITNC-1.0を示し、取得済みのGitHub API情報ではライセンス不明です。適用ライセンスは確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131712165648458054"]
fetched_at: "2026-12-27T09:50:20.578680+00:00"
---

# UniLab

## 出来ること

- 公式READMEによると、Hydraのowner YAMLにactions、observations、rewards、terminations、eventsなどのmanager termsを組み合わせてタスクを構成し、登録されたシミュレータbackendを選択して学習・評価できます。既存termsから作る変種は環境クラスやPythonコードの追加なしで構成できる場合がある、とREADMEは説明しています。

## 目的・背景

- ロボット強化学習で、タスクの意味や環境ライフサイクルを保ちながら、シミュレータ、ハードウェア、学習器を切り替えるための構成可能な基盤として説明されています。

## 依存関係

- READMEのsource workflowはuvを使用します。デモの初回実行ではcheckpointとassetsをHugging Faceから取得すると記載されています。個別backendの依存関係は選択構成によって異なります。

## 実行条件

- READMEにはWindows、Apple Silicon macOS、Linux CUDA、AMD ROCm、Intel XPU向けの文書化された経路があると記載されています。backendとtaskの対応状況はsupport matrixで確認するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のsource workflow: `uv`を導入し、公式リポジトリをcloneして`cd UniLab`、`make setup`を実行し、`uv run demo dance`でデモを起動します。

## 変更履歴

- 2026-12-27: 初回登録
