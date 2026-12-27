---
name: "WordTap"
genre: "other"
url: "https://github.com/hawkhai/wordtap.cn"
repo: "hawkhai/wordtap.cn"
license: "Apache-2.0"
stars: 79
language: "JavaScript"
created: "2026-09-02"
updated: "2026-12-13"
forks: 5
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 67
size_kb: 265039
archived: false
flags: ["unverified"]
risk_notes: "学習データの一部は第三者由来で、各データに個別の権利条件が適用される。READMEはオンライン利用に登録不要と記載する一方、ブラウザー音声の利用可否は端末・ブラウザーに依存し、オンラインサービス利用時に単語や文章がサービス提供者へ送られる場合がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2136824362384961971"]
fetched_at: "2026-12-27T06:42:09.444063+00:00"
---

# WordTap

## 出来ること

- 英文中の単語をクリックして中国語の意味・発音記号を確認し、発音を聞ける。単語、文、全文の読み上げ、語彙の記録、文章や選択範囲のタイピング練習に対応。内蔵教材・単語帳のほか、自分の英文を入力または貼り付けて使える。学習記録は同じブラウザー内に保存される。

## 目的・背景

- 英語の点読を中心に、意味の確認、聞き読み、語彙学習、スペル練習を同じ英文素材で進める学習ツール。READMEによると、主な画面と辞書の説明は中国語。

## 依存関係

- Web開発にはNode.js 20.19以上とnpmが必要。README記載の構成はVue 3、TypeScript、Vite。

## 実行条件

- オンライン版はwordtap.cnで利用でき、READMEでは登録不要と案内。ローカル利用はGitでリポジトリを取得し、npm ciの後にnpm run devを実行する。基本の点読・ECDICT検索・タイピング練習はGatewayなしで使える。音声読み上げはブラウザー機能を利用できるか端末とブラウザーに依存する。

対応言語: 英語の学習素材を扱う。画面と辞書の説明は主に中国語。READMEはアプリの自然言語対応範囲を網羅的には列挙していない。（出典: https://github.com/hawkhai/wordtap.cn）
日本語対応: 日本語UI・辞書説明への対応はREADMEで確認できず不明。英語教材と中国語中心の画面・辞書説明は記載されている。（出典: https://github.com/hawkhai/wordtap.cn）

## 最短手順

- オンライン版を開き、内蔵教材・単語帳を選ぶか英文を入力または貼り付ける。単語をクリックして意味・発音記号を確認し、読み上げやタイピング練習を行う。ローカルでは `git clone https://github.com/hawkhai/wordtap.cn.git`、`cd wordtap.cn`、`npm ci`、`npm run dev` の順に実行する。

## 変更履歴

- 2026-12-27: 初回登録
