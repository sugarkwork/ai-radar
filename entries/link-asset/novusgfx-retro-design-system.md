---
name: "Retro Design System"
genre: "link-asset"
url: "https://github.com/NovusGFX/retro-design-system"
repo: "NovusGFX/retro-design-system"
stars: 81
forks: 3
open_issues: 1
size_kb: 7684
language: "HTML"
created: "2026-04-23"
updated: "2026-10-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120864196610932915"]
fetched_at: "2026-12-07T11:34:13.413223+00:00"
---

# Retro Design System

## 出来ること

- 公式READMEによると、Windows 95、CRT、Mac OS X Aqua、GeoCitiesなどを含む53種のレトロUIテーマを収録。各テーマはHTML/CSSで、デザイントークン、コンポーネント、パターンを含むと説明されている。READMEは、配色・境界線・影・タイポグラフィの再利用や、AIコーディングエージェントへのスタイル参照としての利用を案内している。

## 目的・背景

- READMEでは、AI支援フロントエンド開発、プロトタイピング、レトロなインターフェース制作を用途として挙げている。

## 依存関係

- READMEに記載された基本的な閲覧手順は、テーマフォルダー内のindex.htmlをブラウザーで直接開く方法。ローカル静的サーバーを使う場合の例としてPythonのhttp.serverを示している。全テーマの外部依存関係についてはREADMEに記載がない。

## 実行条件

- README記載の方法では、各テーマのindex.htmlをブラウザーで直接開くか、Pythonでローカル静的サーバーを起動する。プログラムから利用する場合、READMEはmanifest.jsonとtokens/<slug>.cssを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 利用するテーマを選ぶ。
2. tokens/<slug>.cssからトークンを取り込むか、styles/<slug>/index.htmlからトークンやスタイル部分をコピーする。
3. ショーケースのコンポーネントのマークアップパターンを再利用する。

AIコーディングエージェントでは、READMEの例のように特定テーマのindex.htmlをスタイル参照として指定し、同じ配色・書体・境界線・余白などに沿ったページやコンポーネントの生成を依頼する。

## 変更履歴

- 2026-12-07: 初回登録
