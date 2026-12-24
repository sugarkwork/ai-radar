---
name: "Open City Streets"
genre: "other"
url: "https://github.com/rami-maalouf/open-city-streets"
repo: "rami-maalouf/open-city-streets"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿にある徒歩探索とスマートフォンをコントローラーとして使う機能は、提供されたREADME本文では確認できない。READMEではソフトウェアと文書をMITライセンスの対象とし、地図・モデルなど第三者素材には別条件があるとしている。"
stars: 18
forks: 2
open_issues: 3
size_kb: 705496
language: "Rust"
created: "2026-12-12"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133819558657958185"]
fetched_at: "2026-12-24T06:59:08.460280+00:00"
---

# Open City Streets

## 出来ること

- READMEは、実在都市を舞台に車での走行、レース、飛行ができるオープンソースのブラウザーゲームと説明している。Toronto、New York、Beirut、Dubai、San Francisco、Calgaryを掲載。ソロプレイは各都市で可能で、オンラインで友人と遊べる都市としてToronto版を案内している。

## 目的・背景

- READMEは、地元の街を追加するための貢献ガイドを案内している。最初の交差点、ランドマークまでのルート、地域固有の細部から始める方針を説明している。

## 依存関係

- ローカルゲームのREADME手順ではGit、Bun、rustup経由のRustを準備し、`expo/exact`の指定リビジョンをチェックアウトする。ゲーム実行にはWebGPU、WebGL 2、ハードウェアアクセラレーションを有効にしたブラウザーが必要と記載されている。

## 実行条件

- README記載のローカルソロプレイは、サインイン、Cloudflareアカウント、地図APIキーなしで実行できる。独自デプロイには独自ドメイン、データベース、メール、認証情報の設定が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリと`expo/exact`をcloneし、`expo/exact`を`e1d19108811792027266e7184f8c1d5321cf5aea`に切り替えて`bun scripts/exact.mjs setup`を実行する。ゲーム側で`EXACT`を設定し、`bun install --cwd scene --frozen-lockfile`、続けて`bun exact.mjs web --port 8765`を実行してローカルゲームを起動する。

## 変更履歴

- 2026-12-24: 初回登録
