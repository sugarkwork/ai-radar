---
name: "Writing Style Skill"
genre: "prompt-design"
url: "https://github.com/jzOcb/writing-style-skill"
flags: ["unverified"]
risk_notes: "READMEはMITと記載しているが、GitHubのライセンス判定はunknown。改善効果と互換性は作者の説明であり、独立した検証結果はREADMEに記載されていない。 GitHub APIでライセンスを確認できていません。"
repo: "jzOcb/writing-style-skill"
stars: 281
forks: 26
open_issues: 1
size_kb: 11
language: "Python"
created: "2026-03-24"
updated: "2026-03-24"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136061973838057488"]
fetched_at: "2026-12-25T00:56:42.330526+00:00"
---

# Writing Style Skill

## 出来ること

- AIの初稿と利用者の最終稿を記録し、差分から文体ルールを抽出してSKILL.mdを更新する。READMEによると、ルールはP0/P1/P2に分類され、P0は自動適用される。更新前のバックアップとロールバック機能も説明されている。

## 目的・背景

- 利用者が文章を修正した結果を再利用可能な文体ルールとして蓄積するテンプレート。途中の修正履歴は不要で、初稿と最終稿の2つを使用する。

## 依存関係

- observe.pyは依存ライブラリのないPythonスクリプト。improve.pyはLLM CLIを必要とし、claudeを優先して検出する。llm CLIまたは環境変数IMPROVE_LLM_CMDによる独自コマンドも利用できるとREADMEに記載されている。

## 実行条件

- READMEはClaude CodeとOpenClaw（ClawHub）との互換性を記載。手順ではPython 3のコマンドを使用する。OSとPythonの最低バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeではリポジトリをcloneし、~/.claude/skills/my-writing-styleへコピーする。OpenClawでは `npx clawhub@latest install jz-writing-style-skill` を使用する。
2. SKILL.mdの文体ルールを編集するか空欄にし、AIに初稿を書かせる。
3. `python3 scripts/observe.py record-original draft.md` で初稿を記録する。
4. 自分で修正し、`python3 scripts/observe.py record-final final.md` で最終稿を記録する。
5. `python3 scripts/improve.py auto --skill .` でルールを抽出する。

## 変更履歴

- 2026-12-25: 初回登録
