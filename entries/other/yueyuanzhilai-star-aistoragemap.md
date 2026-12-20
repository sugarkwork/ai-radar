---
name: "AI Storage Map"
genre: "other"
url: "https://github.com/yueyuanzhilai-star/AIStorageMap"
repo: "yueyuanzhilai-star/AIStorageMap"
flags: ["unverified"]
risk_notes: "投稿が述べる --runtime-versions 監査、4層保護、Codex Crashpad／runtimes・Claude versions の追加、および CODEX_HOME／CLAUDE_CONFIG_DIR の扱いは、添付READMEの確認できた範囲に記載がなく未確認。"
stars: 0
forks: 1
open_issues: 0
size_kb: 7004
language: "Swift"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Jinde_shen/status/2134528172918268190"]
fetched_at: "2026-12-20T07:31:25.260136+00:00"
---

# AI Storage Map

## 出来ること

- READMEによると、macOSとWindowsでAIデスクトップアプリ、コーディングCLI、IDEエージェント、ローカルモデルランタイムのディスク使用状況を調査するネイティブデスクトップツール。既定の調査はディレクトリやファイルのメタデータを読む読み取り専用方式で、会話データベースを開かず、シンボリックリンクや再解析ポイントをたどらないと説明されている。投稿にあるランタイム版監査の個別仕様は添付READMEでは確認できない。

## 目的・背景

- READMEは、AI関連のキャッシュ、エージェント履歴、仮想マシンデータ、ローカルモデルなどがストレージを占有する一方、一般的なクリーナーではAI固有の保存場所を見落としたり、アクティブな状態データを削除したりする問題を背景として挙げている。これはREADMEの説明であり、独立した実測結果ではない。

## 依存関係

- READMEは「zero-dependency」と説明し、macOSはSwiftUIとPOSIX/Darwin、Windowsは.NET FrameworkとWinForms／Win32 handle transactionsを使用すると記載している。詳細なバージョン要件は添付範囲で確認できない。

## 実行条件

- READMEの説明対象はmacOSとWindows。具体的なOSバージョン要件や追加の実行条件は添付範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの確認できた範囲には、インストールや起動の具体的手順がない。

## 変更履歴

- 2026-12-20: 初回登録
