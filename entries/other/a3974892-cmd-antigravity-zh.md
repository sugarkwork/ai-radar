---
name: "Antigravity-ZH"
genre: "other"
url: "https://github.com/a3974892-cmd/Antigravity-ZH"
repo: "a3974892-cmd/Antigravity-ZH"
license: "unknown"
stars: 162
language: "PowerShell"
created: "2026-12-17"
updated: "2026-12-18"
forks: 14
open_issues: 3
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "READMEは個人学習・自用向けとし、非公式でGoogleのサポート対象外と説明している。クライアントのインストール先ファイルを変更する。リポジトリのライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138335559596880345"]
fetched_at: "2026-12-31T04:23:38.098733+00:00"
---

# Antigravity-ZH

## 出来ること

- Windows版Antigravityデスクトップクライアントで、クライアント内蔵の簡体字中国語UIを有効にする。言語ファイル自体は変更せず、抽出したUIリソースと起動引数を使う。

## 目的・背景

- READMEによると、Antigravity 2.42.0には30言語分のファイルが内蔵され、実験スイッチ「enable-i18n」で多言語機能を制御する。UIの言語選択がすでに使える場合は、設定画面から簡体字中国語を選べばよく、このスクリプトは不要。

## 依存関係

- READMEでは、Windows標準のPowerShellのみを使い、Node.jsやPythonのインストールは不要としている。スクリプトはネット接続やダウンロードを行わず、インストール済みクライアントのファイルを使う。

## 実行条件

- README記載の対象はWindows 10/11（64ビット）のAntigravityデスクトップクライアント。ブラウザー版は対象外。2.42.0に適合し、2.41.1のサポートも記載されている。macOSはこのリポジトリの対象外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Antigravityを完全終了し、リポジトリをZIPで取得して展開後、「一键安装中文.cmd」を実行し、クライアントを再起動する。英語に戻す場合は「卸载-恢复英文.cmd」を実行する。READMEは、クライアント更新後に英語へ戻った場合はインストールスクリプトを再実行すると説明している。

## 変更履歴

- 2026-12-31: 初回登録
