---
name: "ung220z-tool"
genre: "other"
url: "https://github.com/Hut-hzf/ung220z-tool"
flags: ["unverified"]
risk_notes: "READMEによると真機検証済みなのはUNG220Zのみで、その他の機種は未検証。対応機種や各機能の実機での再現性は機種・ファームウェアに依存する。"
repo: "Hut-hzf/ung220z-tool"
stars: 9155
forks: 1904
open_issues: 78
size_kb: 250
language: "Python"
created: "2026-11-15"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 42
commits_90d: 58
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131905691153772748"]
fetched_at: "2026-12-27T06:34:30.112780+00:00"
---

# ung220z-tool

## 出来ること

- 光猫の設定からWeb管理、Telnet、PPPoE、Wi-Fiなどの認証情報を取り出す用途を掲げるツール。ファームウェア識別や機種別の処理、障害切り分けの案内も含むとREADMEに記載。作者は自分の機器での利用を条件としている。

## 目的・背景

- 忘れた管理パスワードの確認や、ブロードバンド設定の移行・セキュリティ確認を目的とする。READMEは、機器の設定データをTelnet経由で読み出す方式を説明している。機能や対応機種についての記述はリポジトリ作者によるもので、UNG220Z以外の実機動作は未確認。

## 依存関係

- READMEにはPython 3.8以上、pipによる追加インストール不要と記載。Linuxの実行スクリプトはPythonとOpenSSLを自動確認するとされる。

## 実行条件

- README記載の実行方法はWindows、Linux、macOS、Android（Termux）。端末と同じネットワーク上の光猫のIPアドレス、Webログイン情報などを指定して使う。機器側でTelnetを利用できる必要があり、スクリプトは有効化を試みると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.8以上の環境でリポジトリを取得し、対象機器に対して `python3 ung220z.py` を実行。対話入力または `-i`、`-u`、`-p` でIPアドレスとログイン情報を指定する。READMEには `--no-browser` などのオプションも記載されている。

## 変更履歴

- 2026-12-27: 初回登録
