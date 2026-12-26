---
name: "video-to-markdown"
genre: "rag"
url: "https://github.com/clipy-recorder/video-to-markdown"
repo: "clipy-recorder/video-to-markdown"
stars: 1018
forks: 814
open_issues: 19
size_kb: 250
language: "Shell"
created: "2026-12-06"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2132743783314063516"]
fetched_at: "2026-12-26T10:30:14.248982+00:00"
---

# video-to-markdown

## 出来ること

- YouTube・Loomのリンクや動画ファイルを、タイムスタンプ付き文字起こしと要点を含むMarkdownに変換する。動画ファイルでは要点ごとのスクリーンショットも出力する。READMEによると、モデルなしの場合は概要用の等間隔フレームを使い、ローカルモデルまたは利用者自身のキーを設定すると発話内容に基づく要点選択もできる。

## 目的・背景

- READMEは、動画をAIエージェントが扱えるMarkdownに変換し、記録や検索に使えるようにする目的を説明している。

## 依存関係

- README記載ではClipy CLIを呼び出すラッパー。Node.js 18.17以降が必要。YouTube・Loomの文字起こし取得や動画ファイルの文字起こしはローカルで行うと説明されている。

## 実行条件

- READMEにはmacOS/Linux向けのシェル実行例とWindows PowerShell向けの実行例がある。未インストールで一度実行する方法、`~/.local/bin`へのインストール、Clipy CLIを直接呼び出す方法を掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは動画ファイル用の多言語モデルと`--language`指定を案内し、オプション例として`ja`を挙げている。日本語の具体的な認識精度や対応範囲は記載なし。（出典: https://github.com/clipy-recorder/video-to-markdown）

## 最短手順

- Node.js 18.17以降を用意し、README記載のコマンドで動画URLまたはファイルパスを指定する。例: `video-to-markdown "https://www.youtube.com/watch?v=<id>"`。出力先やタイトルは`-o`、`--title`で指定でき、言語は`--language`で設定する。

## 変更履歴

- 2026-12-26: 初回登録
