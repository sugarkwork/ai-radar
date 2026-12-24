---
name: "witr"
genre: "other"
url: "https://github.com/pranshuparmar/witr"
repo: "pranshuparmar/witr"
license: "Apache-2.0"
stars: 23744
language: "Go"
created: "2025-12-20"
updated: "2026-12-24"
forks: 839
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11535
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Chenfacai0/status/2133760161349333498"]
fetched_at: "2026-12-24T12:47:49.742264+00:00"
---

# witr

## 出来ること

- プロセス、ポート、コンテナ、ファイルをPIDに結び付け、起動までの親子関係や、サービス・コンテナ・シェルなどの管理コンテキストを調べる。人向けレポート、JSON出力、対話型TUIを提供するとREADMEは説明している。

## 目的・背景

- READMEによると、ps、top、lsof、ss、systemctl、docker psなどは稼働状態やメタデータを示す一方、複数レイヤーにまたがる起動原因の追跡には手作業の突合が必要になる。witrは「なぜ動いているか」を一つのレポートで確認することを目的としている。

## 依存関係

- READMEには配布物を単一の静的バイナリと記載。Unix向けインストールスクリプトではcurlとbashを使用し、FreeBSDではbashとcurlが別途必要とされる。Windows向けの手順はPowerShellを使用する。

## 実行条件

- READMEに記載された対応OSはLinux、macOS、FreeBSD、Windows。READMEの導入例は `witr node`、`witr --port 8080`、`witr --pid 1234 --tree`、`witr --container redis`、`witr all --summary --tree`、`witr --port 8080 --json`。

対応言語: READMEの翻訳版として英語、中国語（簡体字・繁体字）、ロシア語、フランス語、スペイン語、日本語、ポルトガル語（ブラジル）、韓国語、ドイツ語、ウクライナ語、インドネシア語、タイ語、ヘブライ語、トルコ語、イタリア語、アラビア語を掲載。これはREADMEの対応言語であり、ツールの入出力言語対応を示す情報ではない。（出典: https://github.com/pranshuparmar/witr）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のUnix向け導入例: `curl -fsSL https://raw.githubusercontent.com/pranshuparmar/witr/main/install.sh | bash`。Windows PowerShell向け: `irm https://raw.githubusercontent.com/pranshuparmar/witr/main/install.ps1 | iex`。インストール後、例として `witr --port 8080` でポートを保持するプロセスの追跡、`witr` で対話型TUIを起動できる。

## 変更履歴

- 2026-12-24: 初回登録
