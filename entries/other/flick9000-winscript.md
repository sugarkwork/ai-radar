---
name: "WinScript"
genre: "other"
url: "https://github.com/flick9000/winscript"
repo: "flick9000/winscript"
license: "GPL-3.0"
stars: 3175
language: "Astro"
created: "2024-05-29"
updated: "2026-12-20"
forks: 195
open_issues: 8
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 18367
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132994364850700323"]
fetched_at: "2026-12-26T06:48:58.506153+00:00"
---

# WinScript

## 出来ること

- Windowsの不要コンポーネント削除、プライバシー関連設定の変更、パフォーマンス調整、アプリ一括インストール用スクリプトの生成、無人セットアップ用autounattend.xmlの作成を行うツール。READMEではMicrosoft Store、OneDrive、Copilot、Edgeのアンインストール、テレメトリーやバックグラウンド同期の無効化、ChocolateyまたはWingetを使うインストールスクリプト生成、Windows 11のハードウェア要件回避やローカルアカウント作成を説明している。

## 目的・背景

- Windowsの設定を調整・カスタマイズし、不要なコンポーネントの削除やアプリ導入をまとめて行うことを目的とする。パフォーマンス改善などの効果はREADMEに記載された作者側の説明であり、独立した実測結果は提示されていない。

## 依存関係

- アプリ一括インストール用スクリプトはChocolateyまたはWingetを使用する。READMEにはその他の依存関係の記載なし。

## 実行条件

- Windows向け。READMEはPowerShellからの直接実行（irm "https://winscript.cc/irm" | iex）、Wingetでのインストール、またはwinscript.exeへの設定ファイル指定を案内している。対応Windowsバージョンの詳細はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPowerShellコマンド `irm "https://winscript.cc/irm" | iex` で直接実行する。Wingetを使う場合は `winget install winscript`。設定ファイルを読み込む場合は ` .\winscript.exe -i "C:\path\to\config.json" ` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
