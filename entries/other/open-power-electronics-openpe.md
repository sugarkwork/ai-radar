---
name: "OpenPE"
genre: "other"
url: "https://github.com/Open-Power-Electronics/OpenPE"
repo: "Open-Power-Electronics/OpenPE"
stars: 500
forks: 45
open_issues: 7
size_kb: 56136
language: "JavaScript"
created: "2026-11-21"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 87
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Chenfacai0/status/2136106119424553250"]
fetched_at: "2026-12-25T03:49:04.310042+00:00"
---

# OpenPE

## 出来ること

- READMEによると、KiCad 10のネイティブプロジェクトを用いた回路図・PCB・Assembly・Source編集が可能。ngspiceによる過渡解析、Pulsimによるサンプル化制御ループのシミュレーション、ERC・DRC・ARC、Gerber X2・Excellon・基板外形DXFの出力に対応する。Agentはプロジェクトを参照し、編集案を提示できる。Reviewモードで適用する変更を選択する。

## 目的・背景

- 電力電子エンジニア向けに、手動編集とAgentによる提案を共通のローカルプロジェクトと取り消し履歴で扱う設計。GUIとAgentは共通APIを利用し、Coreが編集を検証する。手動編集と対応シミュレーションはAgentなしでも利用できる。

## 依存関係

- READMEではOpen CASCADE、ngspice、Pulsim、Gmsh、Elmerを同梱すると説明している。Agent連携にはCodex、Claude Code、DeepSeek Harness、Pi、Antigravityなどの対応するローカルCLIを使用し、各プロバイダーでサインインする。

## 実行条件

- READMEのインストーラー対象はWindows x64、macOS arm64、Linux x64。Agentへ送るプロンプトやコンテキストは選択したプロバイダーに送信される。KiCadを別途インストールせずに、記載されたローカルチェックと対応製造ファイルの出力を実行できるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから対象OSのインストーラーを取得する。Agentを利用する場合はSettings → Agentsで検出されたCLIのパスを確認し、必要に応じて信頼するCLIを選択してプロバイダーでサインインする。プロジェクトを開き、Workbench chatで @ を入力して部品・ネット・シートを参照する。変更案はReviewモードで確認し、適用するものを選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
