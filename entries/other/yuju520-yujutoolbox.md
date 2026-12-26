---
name: "YujuToolBox"
genre: "other"
url: "https://github.com/yuju520/YujuToolBox"
repo: "yuju520/YujuToolBox"
license: "GPL-3.0"
stars: 304
language: "Rust"
created: "2024-08-26"
updated: "2026-12-22"
forks: 32
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 1523
archived: false
flags: ["unverified"]
risk_notes: "README称各操作会先预览命令和配置差异并在确认后执行；这些行为及列出的功能未独立验证。工具会以root权限修改系统配置，测试功能调用的外部脚本由第三方维护。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132452501756743824"]
fetched_at: "2026-12-26T16:49:43.479669+00:00"
---

# YujuToolBox

## 出来ること

- READMEによると、Linuxサーバーの状態・リソース・通信量を表示し、システム設定、SSH安全設定、TCP/BBR調整、ネットワーク・ハードウェア・ディスクのテスト、Docker管理、AIサービスの利用可否検出とAI CLIツールの導入などを行う。コマンドラインから機能一覧・状態確認・実行計画・機能実行もできる。

## 目的・背景

- READMEは「好看、安全、顺手的 Linux 服务器终端工具箱」と説明し、複数のサーバー運用機能を一つの端末UIにまとめるとしている。

## 依存関係

- ソースからビルドする場合はRust 1.88以上とCリンカーが必要とREADMEに記載。Debian/Ubuntuではbuild-essentialを例示している。テスト機能は列挙された第三者スクリプト等を呼び出すとREADMEに記載。

## 実行条件

- README記載の対象はLinux x86_64 / aarch64。主にDebian/Ubuntu向けで、RHEL系は大部分の機能が利用可能とされる。インストールはcurlまたはwget経由のスクリプト実行、またはReleasesのバイナリ取得で案内されている。CLIのヘルプと出力は現時点で中国語のみ。UIは中国語/英語の切替に対応するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内: `curl -fsSL https://raw.githubusercontent.com/yuju520/YujuToolBox/main/install.sh | sh` をサーバー上で実行し、インストール後に `yuju` を起動する。変更を行わず実行予定のコマンドを表示するには `yuju --dry-run`。

## 変更履歴

- 2026-12-26: 初回登録
