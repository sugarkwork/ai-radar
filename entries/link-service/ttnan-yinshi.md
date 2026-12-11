---
name: "吟诗"
genre: "link-service"
url: "https://github.com/TTNAN/yinshi"
repo: "TTNAN/yinshi"
license: "unknown"
stars: 95
language: "Python"
created: "2026-10-29"
updated: "2026-12-05"
forks: 20
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 33
size_kb: 12627
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/fhwofjow51260/status/2121219286488478138"]
fetched_at: "2026-12-11T06:02:46.224890+00:00"
---

# 吟诗

## 出来ること

- READMEによると、詩の各字に声調付きピンインを表示し、横排・縦排・田字格を切り替えられます。遮字暗唱、選択または手書きの默写、システム音声による朗読、飛花令、詩詞接龍、復習リマインダーなどを備えます。READMEでは、統編教材の読みを既定とし、吟誦の旧読への切り替えや、字ごとの読みの変更にも対応すると説明しています。

## 目的・背景

- READMEは、子どもとの古詩読書や暗唱を助ける用途を掲げています。教材の読み分け、注音付き表示、描紅、暗唱・默写などの学習機能をまとめたウェブツールです。

## 依存関係

- README記載の主な外部依存は、ピンインのpinyin-pro、簡繁変換のopencc-js、詩詞APIおよびCDN、唐詩・宋詩データの配信元です。検索・ランダム・飛花令ではブラウザーから公開APIやCDNへ直接アクセスすると説明されています。

## 実行条件

- READMEによると、サイトはsite/内の静的ファイルで、構築せず静的ホスティングに配置できます。ローカルではJSONを読むためHTTPサーバーが必要で、例として `python3 -m http.server -d site 8080` を示しています。直接index.htmlを開く方法ではブラウザーがJSONを読めないと説明されています。朗読には端末の中国語音声が必要で、利用できない場合はボタンが非表示になります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル起動手順は、リポジトリのルートで `python3 -m http.server -d site 8080` を実行し、ブラウザーで `http://localhost:8080` を開くことです。公開版はREADME記載の吟诗ページを開いて利用できます。

## 変更履歴

- 2026-12-11: 初回登録
