---
name: "Formmatic"
genre: "mcp-server"
url: "https://github.com/reuben-roy/formmatic"
repo: "reuben-roy/formmatic"
license: "MIT"
language: "Python"
created: "2026-11-28"
updated: "2026-12-23"
forks: 0
open_issues: 1
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 1718
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマークは作者による2026-12-16の144回のChromium試行。各条件1回で、README自身が典型的な遅延や自律ナビゲーション性能を確立できないと説明している。比較結果は記載された合成フォーム・モデル・実行条件に限られる。"
stars: 0
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ReubenRoy10/status/2131325508965294223"]
fetched_at: "2026-12-27T18:33:12.635005+00:00"
---

# Formmatic

## 出来ること

- READMEによると、Formmaticはエージェントがすでに使っているChromiumブラウザー上でフォームを埋めるMCPサーバーとスキル。ローカル記録や確認済みの過去回答で解決できる欄をコードで埋め、残った質問だけをエージェントに渡す。回答は根拠となる記録行を引用し、回答をページに反映する前に引用内容との照合を行う。フォーム内容の報告後、送信は行わない。

## 目的・背景

- フォームごとに同じ情報をエージェントが繰り返し入力する手間を減らすことを目的としている。READMEでは、記録済みの回答をコードで処理し、新しい質問だけモデルに扱わせる設計を説明している。性能比較の数値はREADMEに記載された作者のベンチマーク報告であり、記載条件を超えた一般的な効果は確認されていない。

## 依存関係

- READMEには、エージェントが使っているブラウザーをCDP経由で利用し、Chromiumブラウザーに対応するとある。データはローカルフォルダー内のSQLiteとJSONに保存する。依存パッケージの一覧や全依存関係は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEによると、Chromeを含むCDP経由のChromiumブラウザーで動作し、macOS上のChromeが最もよくサポート・テストされている。通常のChromeプロファイル位置を自動検出する。エージェントが独自プロファイルで起動したブラウザーを使う場合はCDPエンドポイントを明示する。エージェント側にはコマンドを実行できる環境が必要。アカウント、サーバー、追加APIキーは不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、対応エージェントに `https://github.com/reuben-roy/formmatic/blob/main/INSTALL.md` を参照してFormmaticをセットアップするよう依頼する。セットアップ後、フォームに対して `fill_form` または `formmatic fill URL` を実行し、残った質問をエージェントに処理させる。送信は行われない。手順の詳細はREADME記載の利用条件・制約を確認する。

## 変更履歴

- 2026-12-27: 初回登録
