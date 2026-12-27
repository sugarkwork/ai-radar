---
name: "Sift"
genre: "agent-framework"
url: "https://github.com/nihirdhamecha/sift"
repo: "nihirdhamecha/sift"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-21"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 1366
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124495691871379821"]
fetched_at: "2026-12-27T03:34:02.480487+00:00"
---

# Sift

## 出来ること

- 履歴書PDFと求人要件を入力し、Jevで候補者ごとの適合スコア、判定、必須要件のチェックを生成する。ブラウザー上では候補者名を伏せたIDで結果を表示し、確認操作後に名前を表示できる。READMEにはWeb UIとコマンドラインの両方が説明されている。

## 目的・背景

- 候補者名を初期表示から隠し、履歴書ごとに要件を確認して候補を絞り込むためのツール。READMEによると、ブラウザー側でIDとファイル名・名前の対応を保持し、サーバーには保存しない設計。選考結果の妥当性や公平性は独立検証されていない。

## 依存関係

- READMEに記載された開発環境ではPython 3.11の仮想環境と`requirements-dev.txt`を使用する。実スコアには`TYPESAFE_API_KEY`が必要で、キーがない場合はモック結果となる。Vercelへのデプロイ手順も記載されている。

## 実行条件

- ローカル開発ではREADMEに`.venv/bin/python start.py`による起動手順がある。VercelではPython 3.12の関数としてデプロイすると説明されている。実スコアを有効にすると、リクエストは設定したJev APIキーに請求されるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルで試す場合は、READMEの手順に従いPython 3.11の仮想環境を作成して`requirements-dev.txt`をインストールし、`.env.example`を`.env`にコピーしてから`.venv/bin/python start.py`を実行する。APIキーなしではモック結果になる。README記載の手順・仕様であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-27: 初回登録
