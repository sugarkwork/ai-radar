---
name: "Anyone3D"
genre: "coding-agent"
url: "https://github.com/CharlieDreemur/Anyone3D"
repo: "CharlieDreemur/Anyone3D"
license: "MIT"
stars: 423
language: "Python"
created: "2026-12-15"
updated: "2026-12-22"
forks: 41
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 14137
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133887702944670149"]
fetched_at: "2026-12-24T05:19:30.917011+00:00"
---

# Anyone3D

## 出来ること

- 1枚の肖像画像をもとに、Blender内でポーズや表情を調整できる3Dヘッドを作るAgent Skillです。READMEでは、生成物に編集可能なshape keysを備え、`smile`と`jawOpen`を例として挙げています。Sam作例については、作者が7通りの組み合わせを開いて確認し、各ポーズで三角形の反転がなかったと報告しています。

## 目的・背景

- 肖像から、表情を調整できるデジタルヒューマンのヘッドを作るためのパイプラインとして紹介されています。GPT Imageで表情シートを作成・確認し、開始メッシュを選んでからBlenderで位置合わせと顔のリグ作成を行う構成です。

## 依存関係

- READMEの導入手順はPythonの依存パッケージを`requirements.txt`からインストールします。通常の手順にはBlenderが必要です。Tripoは任意ですが作者は写真から始める場合に推奨し、Meshyも任意で利用者自身のAPIキーを使う選択肢として説明されています。

## 実行条件

- READMEではPython 3.10以上とBlenderを要求し、Python 3.13、Pillow 12.2、Blender 5.2.5でのテストを記載しています。Blender実行ファイルをPATHに置くか、`BLENDER`環境変数で指定します。Node.js 22以上は高密度スキャンを扱う場合の任意手順に限られます。READMEは英語版と簡体字中国語版を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをCodexのskillsディレクトリへcloneし、`python -m pip install -r requirements.txt`を実行します。新しいセッションに肖像を添付し、README掲載のプロンプトで3種類の正面表情を作成して承認し、開始メッシュを選びます。その後、エージェントがBlenderでメッシュを調整してリグを作成し、`.blend`とレビュー用レンダーを出力します。オフライン確認にはREADME記載の`python tests/smoke.py --scan --keep ../head-demo`を使えます。

## 変更履歴

- 2026-12-24: 初回登録
