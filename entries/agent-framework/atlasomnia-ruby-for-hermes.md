---
name: "Ruby for Hermes"
genre: "agent-framework"
url: "https://github.com/AtlasOmnia/ruby-for-hermes"
repo: "AtlasOmnia/ruby-for-hermes"
flags: ["unverified"]
risk_notes: "Windows 11は練習用プレビューで、実際のメッセージ送信環境は未検証とREADMEに明記されている。"
stars: 123
forks: 11
open_issues: 11
size_kb: 10299
language: "Python"
created: "2026-12-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 97
commits_90d: 97
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134136723554570685"]
fetched_at: "2026-12-22T14:10:01.602506+00:00"
---

# Ruby for Hermes

## 出来ること

- 作者の説明では、RubyはHermesの専用プロファイルで動作し、予定や期限を確認して自発的に通知する。参照可能な情報、割り込みのタイミング、通知先を利用者が選べる。新規インストール時は練習モードで定期チェックは停止している。

## 目的・背景

- 依頼を待たずに期限や未対応事項を知らせる個人アシスタント。READMEの請求書の例では通知のみを行い、支払いは実行しない。

## 依存関係

- RubyのインストールにはHermesが必要。オフラインデモにはHermes、モデル、アカウントは不要。WindowsデモではPython 3.14とtzdataを使用する。

## 実行条件

- macOS/LinuxのデモはPython 3.11以降。Windows 11の手順はPython 3.14を使用。tzdataのインストールにはインターネット接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEに従い、[現在のソース](https://github.com/AtlasOmnia/ruby-for-hermes/archive/refs/heads/main.zip)を展開し、demoとcoreがあるフォルダーで実行する。

Windows 11（Python 3.14）
```powershell
py -3.14 -m venv .ruby-demo
.\.ruby-demo\Scripts\python.exe -m pip install tzdata
.\.ruby-demo\Scripts\python.exe demo\windows_smoke.py
```
作者が示す成功表示は `SMOKE OK`。

macOS/Linux（Python 3.11以降）
```sh
python3 -B demo/sample_briefing.py --workdir "$(mktemp -d "${TMPDIR:-/tmp}/ruby-demo.XXXXXX")"
```
実運用の導入は[公式ガイド](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/QUICKSTART.md)を参照。

## 変更履歴

- 2026-12-22: 初回登録
