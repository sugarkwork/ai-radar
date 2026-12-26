---
name: "OpenGameKit"
genre: "other"
url: "https://github.com/selimagirel/OpenGameKit"
repo: "selimagirel/OpenGameKit"
license: "MIT"
stars: 11
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 106066
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応形式・必要環境は作者の記載に基づくもので、独立した実機検証は行っていない。MITライセンスはソフトウェアと手続き型エンジンに適用されるとREADMEにある一方、同梱キャラクター作品の権利は別扱いとされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136854558525489342"]
fetched_at: "2026-12-26T22:33:16.116957+00:00"
---

# OpenGameKit

## 出来ること

- OpenGameKitは、4つのローカル向けスタジオをまとめるゲーム開発ツールキット。READMEによると、OpenFXはピクセルアニメーションやHUD、ゲーム画面など133プリセット、OpenSFXはレトロ音源72プリセット、OpenTileはタイルやレベル生成13プリセット、OpenSpriteはリグ付き2Dキャラクター5種を収録。素材のカスタマイズ、PNGスプライトシートやatlas.json、WAV、Tiled/Godotリソース等への書き出しに対応すると記載されている。

## 目的・背景

- 4つの独立したピクセルアート・レトロ音源ツールを、素材検索用ワークベンチ、TypeScript SDK、CLI、AIエージェント向けスキルから利用できるようにする構成。各スタジオは単独でも利用可能とREADMEに記載。

## 依存関係

- READMEのQuick StartではNode.js 22.12以降が必要とされ、外部パッケージのインストール、アカウント、APIキーは不要と記載されている。

## 実行条件

- README記載の手順はリポジトリをcloneし、`node bin/ogk.mjs doctor`で確認後、`node bin/ogk.mjs serve --port 4173`でローカルワークベンチを起動する。Node.js 22.12以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、リポジトリをcloneしてディレクトリへ移動し、`node bin/ogk.mjs doctor`を実行する。その後`node bin/ogk.mjs serve --port 4173`で起動。CLI例として、`node bin/ogk.mjs search "samurai slash"`で検索し、`node bin/ogk.mjs generate openfx:attack/samurai-slash --style duskward --frames 16 --fps 24 --engine godot --output ./assets/fx`で生成する手順がある。

## 変更履歴

- 2026-12-26: 初回登録
