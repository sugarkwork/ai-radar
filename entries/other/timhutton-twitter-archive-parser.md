---
name: "Twitter Archive Parser"
genre: "other"
url: "https://github.com/timhutton/twitter-archive-parser"
repo: "timhutton/twitter-archive-parser"
license: "GPL-3.0"
stars: 2434
language: "Python"
created: "2022-11-09"
updated: "2022-11-29"
forks: 108
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 209
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2128781372731146712"]
fetched_at: "2026-12-05T10:25:03.978824+00:00"
---

# Twitter Archive Parser

## 出来ること

- 作者のREADMEによると、Twitterアーカイブの投稿をMarkdownとHTMLに変換し、画像・動画・リンクを埋め込む。アーカイブ内で確認できる元URLへのt.coリンク置換、画像の出力フォルダーへのコピー、DMやフォロワー・フォロー一覧の出力にも対応する。欠けているユーザーハンドルの照会と元サイズ画像の取得は、実行前に確認を求めると説明されている。

## 目的・背景

- 作者は、標準のアーカイブでは投稿データが複雑なJSON形式で、画像リンクやDMの表示にも制約があると説明している。本ツールはアーカイブ内容を扱いやすい形式に変換するためのもの。これらの機能・制約はREADMEにある作者の説明であり、独立した検証結果ではない。

## 依存関係

- 作者によると、一部機能にはPythonモジュールのrequestsとimagesizeが必要。スクリプトがpipでのインストールを提示するか、事前に利用者がインストールできる。

## 実行条件

- READMEにはPython 3で実行する手順が記載されている。対象はダウンロード済みのTwitterアーカイブで、Windowsでは展開フォルダーでPowerShellを開けると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) Twitter設定から自分のアーカイブをダウンロードする。2) アーカイブを展開する。3) parser.pyを展開先フォルダーに保存する（またはGitリポジトリをcloneする）。4) そのフォルダーでコマンドプロンプトを開く。5) `python parser.py` を実行する。これはREADMEに掲載された手順で、実用性や再現性は未確認。

## 変更履歴

- 2026-12-05: 初回登録
