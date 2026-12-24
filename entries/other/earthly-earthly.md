---
name: "Earthly"
genre: "other"
url: "https://github.com/earthly/earthly"
repo: "earthly/earthly"
license: "MPL-2.0"
stars: 12053
language: "Go"
created: "2020-03-12"
updated: "2026-10-26"
forks: 465
open_issues: 742
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 37888
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式README冒頭に積極的な保守終了とEarthly Cloudの終了が明記されている。確認した取得済みREADMEに基づく。 公式READMEによると、Earthlyのオープンソースプロジェクトは積極的な保守を終了し、Earthly Cloud（Satellitesを含む）は2025-07-16に終了。ソースコードはライセンスの下で引き続き公開されている。現在の実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136092551257997778"]
fetched_at: "2026-12-24T16:20:27.980280+00:00"
---

# Earthly

## 出来ること

- Earthfileでビルド手順を定義し、コンテナ内で実行する。READMEは、ターゲット間の依存関係、可能な箇所の並列実行、キャッシュ、他のEarthfileからのターゲット・成果物・イメージの再利用を説明している。

## 目的・背景

- 開発環境とCIで共通して使うビルド自動化の仕組みとして、言語別のビルドツールを置き換えずに包み、ビルドの実行環境を分離する設計。README冒頭にはオープンソース版の積極的な保守終了とCloudサービス終了の告知がある。

## 依存関係

- READMEはBuildKitを基盤技術として挙げている。具体的な依存バージョンや現行環境での依存条件は、取得済みREADMEからは確認できない。

## 実行条件

- READMEはLinux上で動く言語・ビルドツールに対応すると説明し、開発マシンとCIでの利用を想定している。具体的なOS・バージョン要件は取得済みREADMEに記載がなく、現行の動作条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはインストール手順として公式のGet Earthlyページを案内し、導入後の入口としてリポジトリ内のGetting started guideを示している。取得済みREADME本文だけでは個別のコマンド手順までは確認できない。

## 変更履歴

- 2026-12-24: 初回登録
