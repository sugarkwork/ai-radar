---
name: "Astral Codex"
genre: "coding-agent"
url: "https://github.com/bohuis686-creator/AstralCodex"
repo: "bohuis686-creator/AstralCodex"
license: "MIT"
stars: 106
language: "C#"
created: "2026-11-10"
updated: "2026-11-14"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 20248
archived: false
flags: ["unverified"]
risk_notes: "README記載の確認範囲はローカルビルド、自測、動的プレビュー、およびCodex起動済み状態でのウィンドウ交接。コールド起動、複数ディスプレイ、異なるDPI、リモートデスクトップ、異なるインストール版は未確認とされている。通常のWin32 EXE対応・複数ソフト設定・テーマシステムは今後の貢献対象。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2131071450241171541"]
fetched_at: "2026-12-27T23:52:26.898770+00:00"
---

# Astral Codex

## 出来ること

- Windows上でアニメーション付きの開場を再生し、Codex MSIXを起動して実際のCodexウィンドウへ引き継ぐ。Escで開場をスキップできる。既存のCodexデスクトップショートカットをランチャーに接続し、アイコンを保ったまま元ファイルをバックアップし、復元できる。音量、動画の待機・交接時刻、起動識別子、プロセス照合条件などを `launcher.json` で設定可能。READMEでは通常のWin32 EXE対応、複数ソフト設定、テーマシステムは今後の拡張方向とされている。

## 目的・背景

- Windows Codexデスクトップクライアント向けの青白いSFアニメ調起動ランチャー。READMEによると、アニメーション再生、ソフトの起動待ち、実ウィンドウへの交接という仕組みを他のデスクトップソフトにも広げることを目指している。

## 依存関係

- 64ビットWindows 10/11、.NET Framework 4.x/WPF、および正常に起動できるCodexデスクトップクライアントが必要。実行パッケージは完全に展開して使用する。

## 実行条件

- Releasesから `AstralCodex-Windows.zip` を取得して完全に展開し、`AstralCodex.exe` を実行する。アニメーションの確認は `Preview.cmd`。ソースからはプロジェクトルートで `Build.cmd` を実行するか、PowerShellで `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\build.ps1` を実行する。ショートカット接続は実行パッケージのディレクトリで `Install-Desktop.cmd`、復元は `Restore-Desktop.cmd`。インストール後も実行パッケージの場所を固定し、復元に必要な `.integration` フォルダを保持する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから `AstralCodex-Windows.zip` をダウンロードして完全に展開する。2. `Preview.cmd` で開場を確認するか、`AstralCodex.exe` を実行してCodexを起動する。3. 既存のデスクトップショートカットを接続する場合は、実行パッケージのフォルダで `Install-Desktop.cmd` を実行する。元に戻す場合は `Restore-Desktop.cmd` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
