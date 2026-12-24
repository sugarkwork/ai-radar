---
name: "rex-agent-resume"
genre: "coding-agent"
url: "https://github.com/wuyuxiangX/rex-agent-resume"
repo: "wuyuxiangX/rex-agent-resume"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-17"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 101
archived: false
flags: ["unverified"]
risk_notes: "セッション復元、権限設定の維持、プロキシ待機などの効果はREADMEにある作者側の説明で、独立した実機検証や再現性は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136084928697954487"]
fetched_at: "2026-12-24T18:46:52.749944+00:00"
---

# rex-agent-resume

## 出来ること

- Rexの再起動後にコーディングエージェントのセッションを復元するためのプラグイン。READMEではCodex、Pi、Antigravity CLI（agy）の復元ルール追加、Rex内蔵6エージェントへのプロキシ・環境変数の引き継ぎ、権限設定の維持、再起動時のプロキシ接続待機、agyのOSC 7577フックを説明している。これらはREADME記載の機能説明で、独立検証はされていない。

## 目的・背景

- READMEによると、RexのProgram Resumeプロトコルを使う際、複数エージェントの頻繁な再起動で不足する復元ルール、環境変数の引き継ぎ、起動直後のプロキシやTLS接続待ちに対処する目的のプラグイン。

## 依存関係

- READMEに記載された必須条件はpython3とRex。

## 実行条件

- READMEにはRexとpython3が必要とある。導入手順・設定例・LaunchServices環境でのプロキシ設定例は掲載されているが、対応OSや各エージェントの具体的なバージョン条件はREADME抜粋に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `curl -fsSL https://raw.githubusercontent.com/wuyuxiangX/rex-agent-resume/main/install.sh | sh`。Lua設定では `require("rex-agent-resume").setup{}` を使う。状態確認には `rex-resume doctor`、Rex側のルール確認には `rex config check` を案内している。

## 変更履歴

- 2026-12-24: 初回登録
