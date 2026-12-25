---
name: "Adobe Leonardo"
genre: "other"
url: "https://github.com/adobe/leonardo"
flags: ["unverified"]
risk_notes: "目標コントラスト比と生成結果は厳密には一致しない場合がある。READMEではRGB色空間と補間に由来する制約として説明されている。"
repo: "adobe/leonardo"
stars: 2228
forks: 145
open_issues: 69
size_kb: 14660
language: "JavaScript"
created: "2019-10-21"
updated: "2026-07-08"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133546887277855174"]
fetched_at: "2026-12-25T06:27:19.634352+00:00"
---

# Adobe Leonardo

## 出来ること

- 目標コントラスト比を指定して、UI向けの色のスケールを生成する。Webアプリでは基準色と目標比を調整し、URLで設定を共有できる。JavaScriptパッケージは generateContrastColors() を提供する。

## 目的・背景

- 配色を決めた後でコントラストを監査する工程に加え、コントラスト比を起点に配色を設計できるようにする。READMEはWCAGの最低コントラスト基準への適合を支援することを目標としている。

## 依存関係

- READMEによるとD3 Colorを使用する。リポジトリの開発手順にはpnpmが必要。

## 実行条件

- UI開発にはpnpmをインストールする。Node.jsの必要バージョンやOS要件は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UIをローカルで開発する場合、リポジトリのルートで `pnpm install`、`cd docs/ui/`、`pnpm moon run dev` の順に実行する。配色パッケージのテスト開発では、ルートから `cd packages/contrast-colors/`、`pnpm dev` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
