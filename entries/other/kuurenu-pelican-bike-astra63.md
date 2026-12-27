---
name: "Pelican Post | 新宿スカイ便"
genre: "other"
url: "https://github.com/kuurenu/pelican-bike-astra63"
repo: "kuurenu/pelican-bike-astra63"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 3815
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の説明は502 mの沿岸コース「Coral Key」ですが、READMEは新宿周辺での自由移動版を説明しています。元投稿が指す版は確認できません。 元投稿は502 mの沿岸コースと12通の手紙を説明していますが、READMEは新宿周辺の自由移動と街10通・空2通の計12通を説明しています。READMEには過去版への言及がありますが、元投稿の説明がどの版を指すかは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131713174508281930"]
fetched_at: "2026-12-27T09:45:37.220797+00:00"
---

# Pelican Post | 新宿スカイ便

## 出来ること

- READMEによると、新宿駅周辺をペリカンで自転車・徒歩・飛行して探索できます。街に10通、空に2通の手紙があり、回収数の制限時間はありません。地図から24か所へ移動でき、キーボード・マウス・タッチ操作に対応します。建物・道路・鉄道などを含む新宿の街並みを表示します。

## 目的・背景

- 元の島のコース「Coral Key」のペリカン、自転車、手紙を引き継ぎ、新宿での自由移動向けに街と遊び方を作り直したとREADMEに記載されています。README記載の地図は現地の経路案内には使えず、地下街やビル内部なども省略されています。

## 依存関係

- READMEにはThree.js r180のライセンスへの参照があります。その他の依存関係はREADMEで確認できません。

## 実行条件

- README記載のローカル実行にはPython 3とWebGL 2対応ブラウザが必要です。リポジトリのルートで `python -m http.server 8000 --bind 127.0.0.1` を実行します。プレイにアカウントやAPIキーは不要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザでREADMEの「新宿駅南口から出発する」リンクを開きます。ローカルで遊ぶ場合は、Python 3のある環境でリポジトリのルートから `python -m http.server 8000 --bind 127.0.0.1` を実行し、WebGL 2対応ブラウザでローカル版を開きます。基本操作はW/A/Dまたは矢印キーで移動、Z/Xで徒歩と自転車を切り替え、Fで離陸・着地、Mで地図を開きます。

## 変更履歴

- 2026-12-27: 初回登録
