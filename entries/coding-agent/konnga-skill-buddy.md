---
name: "SkillBuddy"
genre: "coding-agent"
url: "https://github.com/konnga/skill-buddy"
flags: ["unverified"]
risk_notes: "添付READMEではOS要件、インストールコマンド、アカウント不要の条件は確認できない。"
repo: "konnga/skill-buddy"
stars: 182
forks: 22
open_issues: 2
size_kb: 18589
language: "TypeScript"
created: "2026-08-06"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 29
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122584519576289306"]
fetched_at: "2026-12-22T14:47:36.615743+00:00"
---

# SkillBuddy

## 出来ること

- 複数エージェントのSkills、MCP設定、AGENTS.mdやCLAUDE.mdなどの指示ファイルを一覧化。コピー間の差分比較と選択した基準からの同期、指示ファイルの読み込み順序確認、重複や無効な参照の検出を行えるとREADMEは説明している。

## 目的・背景

- AIコーディングツールごとに分散した設定やSkillsを一つの画面で確認し、ユーザー単位・プロジェクト単位の管理を整理するためのデスクトップアプリ。

## 依存関係

- READMEはElectronとVue 3を使用すると示している。開発時の依存パッケージやバージョン要件は添付範囲では不明。

## 実行条件

- ユーザー単位・プロジェクト単位の対応範囲はエージェントごとに異なる。例えばWorkBuddyとDoubaoは表ではユーザー単位のみ対応。UIは英語と簡体字中国語を内蔵。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に従い、Skills一覧で対象エージェントと配置範囲を確認し、競合するコピーの差分を比較する。同期元を選び、同期機能を利用する。指示ファイルは対象ディレクトリの読み込み順序と診断結果を確認する。起動・導入コマンドは添付範囲に記載なし。

## 変更履歴

- 2026-12-22: 初回登録
