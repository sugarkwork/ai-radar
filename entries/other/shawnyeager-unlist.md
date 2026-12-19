---
name: "Unlist"
genre: "other"
url: "https://github.com/shawnyeager/unlist"
repo: "shawnyeager/unlist"
license: "MIT"
stars: 31
language: "Python"
created: "2026-08-31"
updated: "2026-09-01"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24
archived: false
flags: ["unverified"]
risk_notes: "READMEはBotがオプトアウトフォームを送信すると説明する一方、リポジトリのスクリプト自体はフォームを送信せず、ブラウザー操作も行わないと明記している。サイトごとの手順の現在の有効性や実用性は未確認。READMEではGrok Botの利用条件も説明されていない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:20:49.972459+00:00"
---

# Unlist

## 出来ること

- people-searchサイトへのオプトアウト依頼を進めるための手順、サイト一覧、状態管理用スクリプトを提供する。READMEによると、Grok Botが手順に従ってフォームを送信し、送信内容を記録する。スクリプト自体はフォーム送信やサイト閲覧を行わず、手紙の生成と進捗管理を担う。

## 目的・背景

- 検索結果に表示される個人情報のオプトアウトを支援する。抑制は内部データの全面削除を意味せず、記録が再掲載されることがあるとREADMEは説明している。

## 依存関係

- README記載のCLI手順ではPython 3を使用する。Grok Botに手順を実行させる方法も記載されているが、その利用条件はREADMEに記載されていない。

## 実行条件

- CLIを使う場合はリポジトリを用意し、profile.example.jsonをprofile.jsonにコピーして編集後、python3 scripts/unlist.pyの各コマンドを実行する。profile.jsonはローカルに保持し、共有テンプレートへ含めないようREADMEが指示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Grok Botに「Read https://github.com/shawnyeager/unlist/blob/master/BOT.md and follow it.」と指示する方法がREADMEに記載されている。CLIでは、README掲載の手順に従ってprofile.jsonを用意し、init、queries、queue --open、next、show、letter、log、followup、statusを実行する。サイト一覧にない対象はcustomとlog-customで記録する。

## 変更履歴

- 2026-12-19: 初回登録
