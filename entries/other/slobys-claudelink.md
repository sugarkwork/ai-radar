---
name: "Claude Link"
genre: "other"
url: "https://github.com/slobys/ClaudeLink"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の終了後にネットワーク設定が自動的に元に戻るという断定に対し、READMEは復元を試みると説明し、デスクトップ利用後の切断操作を案内している。 アカウント停止の防止効果は保証されない。READMEでは復元は試行とされ、成功は保証されていない。"
repo: "slobys/ClaudeLink"
stars: 153
forks: 37
open_issues: 2
size_kb: 3753
language: "C#"
created: "2026-11-11"
updated: "2026-12-10"
archived: false
license: "GPL-3.0"
commits_30d: 25
commits_90d: 93
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136152172064837990"]
fetched_at: "2026-12-25T03:43:39.679182+00:00"
---

# Claude Link

## 出来ること

- 選択したノードでローカルプロキシまたはTUN接続を構成し、設定に応じてIPv6を一時無効化、出口のタイムゾーンに合わせ、CLIと専用確認ブラウザーの言語を設定する。接続を確認してClaude Codeを起動する。終了時は記録に基づき一時設定の復元を試みる。

## 目的・背景

- Claude Code利用前のネットワークと環境の準備を自動化する独立プロジェクト。READMEによれば厳格な事前確認はカスタム互換プリセットであり、公式の停止防止要件ではない。

## 依存関係

- 公式ClaudeデスクトップアプリまたはClaude Code CLIと、自分のノードまたはサブスクリプションが必要。Windowsインストーラーには必要な.NET実行コンポーネントが含まれる。任意の独立フィンガープリント機能ではCamoufoxを追加取得する。

## 実行条件

- Windows 64ビット、macOS 15以降のApple SiliconまたはIntel向け配布。TUNは端末全体のネットワークに影響し、macOSでは管理者承認が必要。Mac版はad-hoc署名でApple公証未取得とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式ClaudeアプリまたはCLIを準備する。2. Claude Linkにノードまたはサブスクリプションを追加する。3. ワークベンチでノードとプロジェクトフォルダーを選択する。4. 準備してClaudeを開く操作を実行し、権限と検査結果を確認する。5. 使用後は「断开」を選択する。

## 変更履歴

- 2026-12-25: 初回登録
