---
name: "muse-tan"
genre: "other"
url: "https://github.com/nyanshiba/muse-tan"
repo: "nyanshiba/muse-tan"
license: "MIT"
stars: 292
language: "Python"
created: "2026-11-08"
updated: "2026-11-29"
forks: 39
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 215
archived: false
flags: ["unverified"]
risk_notes: "Xの取得先は非公式・未文書化で、予告なく変更・廃止される可能性があります。Instagramの画像取得は公開埋め込みページを利用し、READMEはInstagramの規約が自動収集を禁じていると記載しています。Xの一括取得・ポーリング・取得内容の再配布もREADMEで禁止されています。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/fzc8848848/status/2127689467427164257"]
fetched_at: "2026-12-02T05:16:09.205132+00:00"
---

# muse-tan

## 出来ること

- READMEによると、`custom.x_thread`と`x_post_fetch`は、ブラウザ・ログイン・APIキーなしで公開X投稿、スレッド、返信、引用、ノート、記事全文を読むためのコネクタとスキルです。Python標準ライブラリのみの単一ファイルとしてCLIでも利用できます。別の`custom.instagram_media`と`instagram_collection_media`は、保存コレクション内の投稿画像を取得するコネクタとスキルです。

## 目的・背景

- 作者は、他のMuseユーザーにも役立つ技能を選んで公開するリポジトリと説明しています。X用ツールは個別投稿を読む用途で、一括収集やポーリング、取得した投稿内容の再配布には使わないようREADMEで案内しています。

## 依存関係

- X用CLIはPython標準ライブラリのみとREADMEに記載されています。Instagram用コネクタは、コレクションのメタデータ取得にMuse内蔵Instagramコネクタ（`instagram-cli`とログイン済みアカウント）を利用すると説明されています。

## 実行条件

- Museで使う場合は、README記載のディレクトリをMuseのホーム内の同じパスへコピーします。X用CLIはPython 3で実行する例が示されています。Xの取得対象は公開投稿で、削除済み・保護・年齢制限付き投稿は取得できないとREADMEに記載されています。Instagramの画像取得は小規模かつオンデマンドの個人参照用と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Museで使う場合は、README記載の`workspace/custom-connectors/custom.x_thread/`と`workspace/custom-skills/x_post_fetch/`をMuseのホーム内の同じパスへコピーします。CLIでは `python3 workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>"` の形式で実行します。JSON出力には`--json`、単一投稿モードには`--mode post`を付ける例が示されています。

## 変更履歴

- 2026-12-04: 初回登録
