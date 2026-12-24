---
name: "ARTEX Guard"
genre: "other"
url: "https://github.com/andymunro-gif/artex-guard"
repo: "andymunro-gif/artex-guard"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 323
archived: false
flags: ["unverified"]
risk_notes: "Windowsの--liveは、作者によると模擬出力を使った単体テストでのみ検証され、実機では未実行です。検出結果はARTEX感染の確定を意味せず、ポートなどの一致には正常なソフトウェアが含まれる可能性があります。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135751873638621623"]
fetched_at: "2026-12-24T04:16:54.349403+00:00"
---

# ARTEX Guard

## 出来ること

- 公式READMEによると、指定したファイル、ログ、シェル履歴、エージェントまたはMCP設定をローカルで調べ、公開レポート由来のARTEX指標や挙動パターンに一致する項目を報告します。`--live`では実行中プロセスのコマンドラインとTCP待受ポートも検査します。検出結果は調査の手掛かりであり、感染の確定ではありません。

## 目的・背景

- 作者は、ARTEXおよび類似するエージェント型AI攻撃フレームワークの痕跡をローカルで確認するツールとして説明しています。検査対象には、公開指標に基づくファイル名・文字列・ログ・ポート・SHA-256ハッシュのルールと、公開レポートに記述された挙動に基づくヒューリスティックが含まれます。

## 依存関係

- READMEではPython 3.9以降の標準ライブラリを使い、pipによる依存パッケージのインストールは不要とされています。通常のファイル検査はネットワーク通信を行わず、スキャンしたファイルを変更・移動・削除しないと説明されています。macOS/BSDの`--live`は`ps`と`lsof`、Windowsの`--live`はPowerShellまたは`tasklist`と`netstat`を利用します。

## 実行条件

- Linux・macOS・Windowsでファイルとログを検査でき、Python 3.9以降が必要です。`--live`はLinuxの`/proc`、macOS/BSDの`ps`・`lsof`、WindowsのPowerShell CIMまたは`tasklist`と`netstat`を使用します。Windowsの`--live`は作者が実機で確認しておらず、模擬出力による単体テストのみです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した後、対象を指定して`python3 artex_guard.py /path/to/folder`を実行します。実行中プロセスと待受ポートも調べる場合は`python3 artex_guard.py --live`、対象パスも同時に調べる場合は`python3 artex_guard.py --live /var/log /etc`を使います。作者は、信頼できない環境では`python3 -I artex_guard.py /path/to/folder`で隔離モードを使う方法も案内しています。

## 変更履歴

- 2026-12-24: 初回登録
