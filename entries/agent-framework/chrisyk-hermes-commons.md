---
name: "hermes-commons"
genre: "agent-framework"
url: "https://github.com/Chrisyk/hermes-commons"
repo: "Chrisyk/hermes-commons"
license: "MIT"
stars: 30
language: "Python"
created: "2026-11-20"
updated: "2026-11-24"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 73
size_kb: 1752
archived: false
flags: ["unverified"]
risk_notes: "READMEにある246技能・53バージョン・42件の競合という数値は作者自身の4 profileでの監査結果で、独立検証は確認できていません。READMEはWindowsのCI対応を記載していますが、Linuxと比べて実環境での利用実績は少ないとしています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124352205700346355"]
fetched_at: "2026-12-26T20:27:40.680116+00:00"
---

# hermes-commons

## 出来ること

- 複数のHermes profileから共通のskillsフォルダを使い、profile間で技能の変更を共有できます。導入時に技能の重複や競合を確認して統合案を作成し、適用前にバックアップを取る手順があります。Hermesの技能ツール経由の変更をprofile・セッション付きでgit記録し、技能ごとのログ確認や取り消し、競合の段階的な統合、共有技能を隠すprofile内コピーの検出も案内されています。これらはREADMEに記載された機能で、独立した動作検証はしていません。

## 目的・背景

- 複数のHermes profileに技能のコピーがあると、修正が他のprofileに反映されず内容がずれていく問題に対し、技能を共有フォルダに置いて変更を各profileで使えるようにするプラグインです。作者は自身の4 profileで246技能を監査し、53種類の異なる版と42件の実際の競合を見つけたとREADMEで報告しています。この数値は作者の報告です。

## 依存関係

- READMEではHermes 0.23.0以降とgitが必要とされています。

## 実行条件

- README記載の対応OSはLinux、macOS、Windowsです。WindowsはCI runnerでテスト済みですが、Linuxより実環境での利用が少ないとの説明があります。導入はHermes pluginとして行い、対象profileで有効化してセットアップします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`hermes plugins install Chrisyk/hermes-commons --enable`、続いて`hermes commons setup`を実行し、表示された統合案を確認してから`hermes commons setup --apply`を実行する流れです。必要に応じて`hermes commons check`で状態を確認します。READMEは事前にskillsをバックアップするよう案内しています。

## 変更履歴

- 2026-12-26: 初回登録
