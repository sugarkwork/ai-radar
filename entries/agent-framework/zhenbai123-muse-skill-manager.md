---
name: "muse-skill-manager"
genre: "agent-framework"
url: "https://github.com/zhenbai123/muse-skill-manager"
repo: "zhenbai123/muse-skill-manager"
stars: 69
forks: 9
open_issues: 0
size_kb: 726
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hgg1668/status/2134680726788620441"]
fetched_at: "2026-12-21T08:09:31.703476+00:00"
---

# muse-skill-manager

## 出来ること

- READMEによると、Museのシステム技能と自作技能を分類し、呼び出し記録に基づく利用状況、重複候補、健康状態を管理パネルに表示する。呼び出し例のコピーやパネルの刷新にも対応すると説明されている。記録が取得できない場合は未知と表示する。

## 目的・背景

- 多数の技能を導入した際に、用途や重複、利用状況を把握しやすくする。重複候補は人による確認が必要。READMEでは棚卸しは読み取り専用とし、整理時は確認後にバックアップしてアーカイブすると説明している。

## 依存関係

- 単独の棚卸しスクリプトはPython標準ライブラリのみを使用するとREADMEに記載。導入方法にはGitまたはskills CLIも示されている。

## 実行条件

- Museのカスタム技能ディレクトリを利用する。READMEの配置例は ~/workspace/custom-skills/muse-skill-manager。OS別の対応条件とPythonの最低バージョンは不明。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/zhenbai123/muse-skill-manager ~/workspace/custom-skills/muse-skill-manager
2. Museに「给我做一个技能管理面板」と依頼する。
3. 更新時は「刷新技能面板」と依頼する。
単独の棚卸しには python3 scripts/inventory.py --json inventory.json --md inventory.md を使用する。

## 変更履歴

- 2026-12-22: 初回登録
