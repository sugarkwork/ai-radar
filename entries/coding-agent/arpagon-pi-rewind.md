---
name: "pi-rewind"
genre: "coding-agent"
url: "https://github.com/arpagon/pi-rewind"
repo: "arpagon/pi-rewind"
license: "MIT"
stars: 125
language: "TypeScript"
created: "2026-02-24"
updated: "2026-12-17"
forks: 13
open_issues: 6
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 189
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADME記載の過去の測定報告であり、遅延を保証するものではありません。投稿の「node_modulesを削除しない」はREADMEの安全な復元に関する説明と一致しますが、投稿にある「ブランチをまたぐ復元を防止」はREADMEでは cross-branch restore をブロックすると説明されています。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121860813757555177"]
fetched_at: "2026-12-17T23:28:33.125347+00:00"
---

# pi-rewind

## 出来ること

- 作業ツリーをGitベースでスナップショットし、/rewindでチェックポイントを選択して差分を確認してから復元できます。ファイルのみ、会話のみ、または両方を復元する選択肢があり、Esc二度押しではファイルのみを素早く巻き戻せます。復元を戻す複数段階のredoスタックも備えます。READMEによると、node_modules、.venv、大きなファイルは復元時に削除せず、別ブランチのチェックポイントからの復元をブロックします。

## 目的・背景

- READMEでは、Pi向け既存拡張に専用の/rewindコマンド、差分プレビュー、redoスタックがない点を挙げ、それらをまとめた拡張として説明しています。

## 依存関係

- ファイルチェックポイントにはGitの作業ツリーが必要です。bare repositoryではファイルチェックポイントを作成せず、.gitディレクトリも対象外です。

## 実行条件

- Piの拡張として利用します。README記載の導入方法は npm:pi-rewind または github.com/arpagon/pi-rewind を pi install に渡す方法です。開発時はGit clone後に pi -e ./pi-rewind/src/index.ts で読み込む手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:pi-rewind` または `pi install github.com/arpagon/pi-rewind` を実行して導入します。作業ツリーでチェックポイントを選ぶには `/rewind` を使います。復元前に差分が表示され、ファイル復元では作業ファイルとステージ領域の変更をプレビューします。

## 変更履歴

- 2026-12-17: 初回登録
