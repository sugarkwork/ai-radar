---
name: "StoryCraft"
genre: "image-gen"
url: "https://github.com/cn-vhql/StoryCraft"
repo: "cn-vhql/StoryCraft"
license: "MIT"
stars: 389
language: "Python"
created: "2026-01-24"
updated: "2026-03-07"
forks: 70
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10254
archived: false
flags: ["unverified"]
risk_notes: "READMEはTongyi Qianwenの新規利用者向け無料枠に言及していますが、対象モデル、利用上限、期間、アカウント・APIキー・カード要件はこの資料だけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136759423582237002"]
fetched_at: "2026-12-26T10:48:06.766776+00:00"
---

# StoryCraft

## 出来ること

- READMEでは、アイデアからの物語生成、ページごとの挿絵生成、文章編集、画像の再生成、PDF出力を案内しています。中国語と英語の二言語対応、8種類の画風、Kindle端末やタブレット向けのPDF出力も機能として記載されています。これらはREADME上の説明で、生成品質や実用性の独立評価ではありません。

## 目的・背景

- 子ども向けの個別絵本を作るためのアプリとしてREADMEで紹介されています。

## 依存関係

- READMEの導入手順ではPython 3.11以降と`requirements.txt`の依存パッケージを使用します。物語・画像生成にはTongyi QianwenのAPIキーが必要と記載され、Doubaoを画像生成サービスとして設定する手順もあります。

## 実行条件

- README記載の起動方法は`streamlit run src/app.py`です。`.env`にAPI設定を行い、起動後にブラウザーで利用する手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEには日本語版READMEへのリンクがあるが、アプリの日本語入力・出力対応は記載されておらず不明。（出典: https://github.com/cn-vhql/StoryCraft）

## 最短手順

- リポジトリを取得し、`pip install -r requirements.txt`を実行。`.env.example`を`.env`へコピーしてAPIキーを設定し、`streamlit run src/app.py`で起動します。画面で物語の案を入力して生成・編集し、画風を選んで挿絵を生成後、プレビューしてPDFを出力する流れです。

## 変更履歴

- 2026-12-26: 初回登録
