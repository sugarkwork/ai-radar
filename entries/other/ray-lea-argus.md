---
name: "Argus"
genre: "other"
url: "https://github.com/Ray-lea/Argus"
repo: "Ray-lea/Argus"
license: "AGPL-3.0"
stars: 32777
language: "Rust"
created: "2026-10-12"
updated: "2026-12-22"
forks: 1087
open_issues: 225
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 67936
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135403237016776772"]
fetched_at: "2026-12-22T21:44:30.952575+00:00"
---

# Argus

## 出来ること

- Windowsのプロセス、性能、履歴、ファイル占有、サービス、スタートアップ項目、ネットワーク接続を表示・管理するタスクマネージャー。プロセスの検索・並べ替え・終了、優先度やCPUコアの調整、CPU温度・電力やディスクSMART情報の表示などをREADMEが案内しています。MCP経由のローカルAIクライアントからの情報照会にも対応するとされていますが、既定では無効です。システムタスクマネージャーとの速度比較値はプロジェクト側の記載で、READMEは測定条件としてアイドル状態のPCで画面表示までの時間の中央値と説明しています。独立した再測定値ではありません。

## 目的・背景

- READMEは、RustからWindowsのネイティブAPIを直接呼び出し、GPUI Kitのネイティブコンポーネントで画面を構築したと説明しています。Windows標準のタスクマネージャーより速く、情報量の多い代替を目指すプロジェクトです。

## 依存関係

- READMEに記載された画面構築用コンポーネントはGPUI Kitです。詳細な依存パッケージ一覧は、提示されたREADME本文では確認できません。

## 実行条件

- README記載の対応環境はWindows 10/11、x64またはARM64です。AGPL-3.0-or-laterとREADMEのバッジに記載されています。CPU温度の表示にはカーネルセンサーを有効にする必要があると説明されています。

対応言語: READMEには簡体字中国語、繁体字中国語、英語、スペイン語、ドイツ語、日本語、韓国語、フランス語、ロシア語、トルコ語、ブラジルポルトガル語、ウクライナ語、アラビア語のREADME版へのリンクが掲載されています。これはREADMEの翻訳一覧であり、アプリUIの対応言語一覧を示すものとは確認できません。（出典: https://github.com/Ray-lea/Argus）
日本語対応: 日本語READMEへのリンクがあるため、READMEの日本語版は案内されています。アプリのUIや個々の機能が日本語に対応するかは提示された本文では確認できません。（出典: https://github.com/Ray-lea/Argus）

## 最短手順

- READMEの「下载（ダウンロード）」から配布物を取得して起動します。AIクライアントからMCPで照会する場合は、README記載の使用説明を参照してください。MCPアクセスは既定で無効です。

## 変更履歴

- 2026-12-22: 初回登録
