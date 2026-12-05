---
name: "M PLUS Fonts"
genre: "other"
url: "https://github.com/coz-m/MPLUS_FONTS"
repo: "coz-m/MPLUS_FONTS"
license: "OFL-1.1"
stars: 1291
language: "Python"
created: "2019-12-07"
updated: "2026-11-24"
forks: 70
open_issues: 13
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 964782
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/studio_yebisu/status/2124871337391030364"]
fetched_at: "2026-11-24T09:33:45.179008+00:00"
---

# M PLUS Fonts

> 出典の確認日時: 2026-11-24 09:33 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- M PLUS 1、M PLUS 2、M PLUS 3、M PLUS U、M PLUS 1 Code、M PLUS Code Latinのフォントをビルドできます。全ファミリーの一括ビルドのほか、ファミリー別のビルドも用意されています。

## 目的・背景

- `.glyphs`ソースからUFOマスターを作成し、必要な補間や漢字のマージを経て、可変フォント、静的TTF/OTF、Webフォントを生成する手順を説明しています。

## 依存関係

- READMEによると、Python 3.9以上が必要で、3.12が推奨されています。それ以外の依存関係は`requirements.txt`からローカルの`venv/`へインストールします。

## 実行条件

- コマンドはリポジトリのルートで実行します。全ファミリーのビルドは時間がかかり、作業ディレクトリを先に削除します。単一ファミリーのビルドは`make clean`を実行しないため、ソースに大きな変更がある場合は先に実行するようREADMEが案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.12を使う場合は、`python3.12 -m venv venv`、`venv/bin/pip install --upgrade pip`、`venv/bin/pip install -r requirements.txt`の順に実行し、その後、作りたいファミリーに応じて`make build_MPLUS1`や`make build_MPLUS3`などを実行します。出力先は`fonts/<Family>/`です。

## 変更履歴

- 2026-12-05: 初回登録
