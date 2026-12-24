---
name: "KritaRelay"
genre: "coding-agent"
url: "https://github.com/enhengX/krita-relay"
repo: "enhengX/krita-relay"
license: "MIT"
stars: 53
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 1
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 6045
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はmacOSのみ・version 0.1.0と述べていますが、添付READMEはmacOSとWindows x64に対応とし、Windowsでは0.2.0以降が必要としています。投稿の対応OSとバージョン情報はREADMEと一致しません。 投稿本文の「mac only」「version 0.1.0」は、添付READMEの対応条件と食い違います。READMEではmacOSとWindows x64に対応し、Windowsは0.2.0以降が必要とされています。README掲載の作例は作者の説明であり、独立した動作検証ではありません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NMbuilds/status/2135996647272292654"]
fetched_at: "2026-12-24T07:19:55.943146+00:00"
---

# KritaRelay

## 出来ること

- READMEによると、CodexやClaude Codeなどの画像を扱えるエージェントからKrita上の画像を編集できます。CLIとKritaプラグインを介してキャンバスを確認し、レイヤーや画像の編集、注釈、書き出し、Undo/Redoなどを行う構成です。

## 目的・背景

- エージェントに変更内容を伝え、Krita内で編集してから、人がUndoや微調整を行ったり、作業を続けたりできるようにするツールです。

## 依存関係

- README記載の導入手順ではuvとKritaが必要です。利用するエージェントは画像の閲覧、ファイルの読み書き、シェルコマンド実行に対応している必要があります。外部エージェントがプレビューやコマンド出力をモデル提供元へ送る場合があるとREADMEに記載されています。

## 実行条件

- Krita 5（Qt5 / PyQt5）のmacOSまたはWindows x64に対応。WindowsではKritaRelay 0.2.0以降が必要です。CLI、プラグイン、スキルを導入し、KritaのPython Plugin Managerで「KritaRelay Bridge」を有効化してKritaを再起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、画像プロジェクトのルートでuvを使ってCLIをPyPIから導入し、Codexなら `krita-relay setup`、Claude Codeなら `krita-relay setup --target claude` を実行します。Kritaでプラグインを有効化して再起動した後、`krita-relay doctor` の `result.bridge_connected` がtrueであることを確認します。画像を開いて編集指示を送り、必要に応じてPNG/JPEGへ書き出します。

## 変更履歴

- 2026-12-24: 初回登録
