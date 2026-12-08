---
name: "Skiff"
genre: "other"
url: "https://github.com/DrizzleTime/Skiff"
repo: "DrizzleTime/Skiff"
license: "MIT"
stars: 319
language: "Rust"
created: "2026-06-07"
updated: "2026-06-29"
forks: 16
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 507
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は重要データが誤削除されないと述べるが、READMEはキャッシュ内容の削除やパッケージアンインストールを説明し、Flatpakアプリデータ削除を高リスクとしている。投稿の危険度表示もREADMEでは確認できない。 投稿者は各項目の高危険度・低危険度表示と、重要データが誤削除されない旨を述べているが、READMEではその表示や安全性は確認できない。READMEはFlatpakアプリデータの削除を高リスクとし、キャッシュ内容の削除やパッケージアンインストール等の実操作を説明している。macOS・Windows向け配布物は署名されていない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/bkdgiffug/status/2120955034255192226"]
fetched_at: "2026-12-08T09:47:24.782175+00:00"
---

# Skiff

## 出来ること

- ホームディレクトリのディスク使用状況、定義済みキャッシュ、大容量ファイル、重複ファイル、アプリケーションを調査できます。選択した大容量・重複ファイルは確認後にシステムのゴミ箱へ移動し、アプリは各OSの登録済みアンインストール手段を使って削除します。CLIからJSON出力もできます。

## 目的・背景

- ディスク使用状況や整理候補を確認し、不要なキャッシュ・ファイル・アプリを整理するためのローカルツールです。AIスマート分析画面ではローカルスキャン結果の説明と整理候補を提示するとREADMEにあります。

## 依存関係

- README記載の技術構成はTauri 2、Rust 2021、React 19、TypeScript、Vite、Bunです。Linuxでの開発にはWebKitGTK等のTauri関連デスクトップライブラリが必要です。

## 実行条件

- Linux、macOS、Windowsに対応するとREADMEに記載されています。ユーザー向けの現行リリース対象はLinux、macOS ARM64、Windowsです。macOSとWindowsのインストーラーは未署名です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OSに合うパッケージをGitHub Releasesから取得します。CLIでは `skiff cleanup scan` などで候補を確認し、状態を変更する `cleanup run`、`files delete`、`agents clean`、`packages uninstall` には明示的な `--yes` が必要です。大容量・重複ファイルは既定でゴミ箱へ移動します。

## 変更履歴

- 2026-12-08: 初回登録
