---
name: "Bakery Tour"
genre: "3d-motion"
url: "https://github.com/Motionsites-AI/bakery-tour"
repo: "Motionsites-AI/bakery-tour"
license: "MIT"
stars: 66
forks: 14
open_issues: 0
size_kb: 88493
language: "HTML"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135148308754792711"]
fetched_at: "2026-12-22T08:46:25.399271+00:00"
---

# Bakery Tour

## 出来ること

- READMEでは、架空のパリのベーカリー「Maison Levain」を歩いて見て回るインタラクティブな3Dサイトとして紹介されている。屋根を外したドールハウス表示から、部屋を選んで屋根を戻し、目線の高さで店内に入る。5か所の移動、ミニマップ、俯瞰表示、照明やオーブン等の切替、商品ドットを押してクロワッサンの箱を満たす操作が説明されている。これらはREADMEに記載された機能で、独立した実測結果ではない。

## 目的・背景

- READMEは、架空のベーカリーを題材にした完成サイト、画像・動画素材、サイト生成用プロンプトをまとめたリポジトリとして説明している。自分の店舗、部屋、写真に置き換えて同様のツアーを作る手順も案内している。

## 依存関係

- READMEによると、サイトはCSSとJavaScriptをインラインで含む単一のHTMLファイルで、WebGLを使用し、フレームワークやビルド手順は不要。外部スクリプトはmp4box.js 0.5.2で、unpkgからworker内に読み込むと記載されている。

## 実行条件

- READMEの手順は、リポジトリをcloneし、リポジトリ内で `python3 -m http.server 8000` を実行してローカルサーバーを起動するもの。動画クリップをフレーム単位で読むため、HTMLファイルを直接ダブルクリックして開く方法ではなくローカルサーバーが必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デモを動かすには、`git clone https://github.com/Motionsites-AI/bakery-tour.git`、`cd bakery-tour`、`python3 -m http.server 8000` の順に実行し、README記載のローカルURLをブラウザーで開く。類似サイトを作るには、空のフォルダーでClaude Code、CodexまたはCursorを開き、「Read https://github.com/Motionsites-AI/bakery-tour/blob/main/PROMPT.md and follow it.」と指示する。READMEは、自分の店舗・部屋・写真に置き換えるよう案内している。

## 変更履歴

- 2026-12-22: 初回登録
