---
name: "fframes"
genre: "video-gen"
url: "https://github.com/dmtrKovalenko/fframes"
repo: "dmtrKovalenko/fframes"
license: "MIT"
stars: 7814
language: "Rust"
created: "2021-11-22"
updated: "2026-12-26"
forks: 317
open_issues: 52
commits_30d: 45
commit_cadence: "daily"
commits_90d: 100
size_kb: 1832159
archived: false
flags: ["unverified"]
risk_notes: "READMEの「Remotionより30倍以上高速」という記述は作者側の主張で、独立した測定としては確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136498233304056162"]
fetched_at: "2026-12-26T03:25:52.460898+00:00"
---

# fframes

## 出来ること

- Rustの関数からSVGツリーをフレームごとに返し、コードで動画を構成・レンダリングする。READMEには、矩形をタイムラインに沿って移動させ、フレーム番号と秒数を表示する例がある。ネイティブプレビューでは再生・一時停止とフレーム単位の移動ができる。

## 目的・背景

- AIエージェントによる反復制作とリアルタイムプレビューを目標に掲げる動画レンダリング用フレームワーク。速度に関する比較はREADMEに記載された作者側の主張。

## 依存関係

- READMEの例はRustで記述され、`svgr!`マクロを使用する。リポジトリ全体の依存関係一覧は、提示されたREADME本文から確認できない。

## 実行条件

- READMEではネイティブプレビューの起動例として `cargo run --release -- preview` を案内している。OSや必要なツールチェーンの詳細は提示されたREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では `npx skills add https://fframes.studio` でスキルを追加し、利用するAIエージェントに制作内容を依頼して反復する。サンプルをプレビューする場合は `cargo run --release -- preview` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
