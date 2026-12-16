---
name: "LDtk (Level Designer Toolkit)"
genre: "other"
url: "https://github.com/deepnight/ldtk"
repo: "deepnight/ldtk"
license: "MIT"
stars: 5174
language: "Haxe"
created: "2020-05-29"
updated: "2026-11-24"
forks: 342
open_issues: 395
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 154067
archived: false
flags: ["unverified"]
risk_notes: "GPT 6.3 Astraとの連携や、ゲーム制作の品質・効果は添付READMEでは確認できていません。投稿者の説明に基づく主張であり、独立した動作確認や効果測定は未実施です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/unicodef1wn/status/2132701206975795264"]
fetched_at: "2026-12-16T03:46:34.142278+00:00"
---

# LDtk (Level Designer Toolkit)

## 出来ること

- 公式READMEはLDtkを、使いやすさを重視したオープンソースの2Dレベルエディターと説明しています。Electronアプリとして実行でき、Hideのエディタープラグインとしての組み込みや、NW.jsでの実行方法も記載されています。

## 目的・背景

- READMEによると、LDtkは2Dレベルの設計に使うツールです。投稿者は複数のリポジトリをGPT 6.3 Astraに与えることでゲームスタジオ級になると述べていますが、添付READMEはその連携や効果を説明していません。

## 依存関係

- ソースからビルドする場合、READMEは最新のHaxeコンパイラーと、Node.jsに同梱されるNPMを要求しています。インストール手順ではHaxeライブラリと、appディレクトリ内のNPM依存関係を導入します。

## 実行条件

- READMEには、ビルド後にappディレクトリからnpm run startで起動する手順があります。HideプラグインやNW.jsでの実行方法も記載されています。対応OSやGPTエージェントとの実行条件は添付READMEからは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合、リポジトリのルートでhaxe setup.hxmlを実行し、appディレクトリでnpm iを実行します。ルートに戻ってhaxe main.debug.hxml、続けてhaxe renderer.debug.hxmlを実行し、appディレクトリからnpm run startで起動します。

## 変更履歴

- 2026-12-16: 初回登録
