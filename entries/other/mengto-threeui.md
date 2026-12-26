---
name: "ThreeUI Community"
genre: "other"
url: "https://github.com/MengTo/threeui"
repo: "MengTo/threeui"
license: "MIT"
stars: 7921
language: "HTML"
created: "2026-08-21"
updated: "2026-11-17"
forks: 734
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48313
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:59:20.005289+00:00"
---

# ThreeUI Community

## 出来ること

- READMEによると、ThreeUI CommunityはReactコンポーネントの閲覧・利用向けライブラリ。50個のCommunity親コンポーネント、111ルート、141個の無料バリアント記録と23個の単体コンポーネントを収録し、検索、テーマ、レスポンシブ表示、ライブレンダラー、コントロール、バリアント選択、ソース表示を備える。ProおよびBetaコンポーネントは含まれない。

## 目的・背景

- READMEでは、ThreeUIのオープンソース・ログイン不要版として説明されている。カタログがメインプロジェクトとの製品上の違いで、Communityコンポーネントには無料のバリアントとコントロールが含まれるとのこと。

## 依存関係

- ローカル実行にはnpmを使う。Reactパッケージとしては@designcodeio/threeuiを導入する手順が記載されている。

## 実行条件

- README記載のローカル起動手順は、リポジトリでnpm installを実行後、npm run devを実行するもの。パッケージ利用時は、コンポーネントと共有スタイルをimportする例がある。HTMLドキュメント全体を描画するコンポーネントでは、必要なランタイムファイルを公開ディレクトリへコピーするか、利用可能なsourceUrlまたはassetBaseUrlプロパティを設定するよう説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してnpm install、npm run devを実行する。Reactアプリへのパッケージ導入ではnpm install @designcodeio/threeuiを実行し、利用するコンポーネントと@designcodeio/threeui/style.cssをimportする。

## 変更履歴

- 2026-12-26: 初回登録
