---
name: "slashfx"
genre: "3d-motion"
url: "https://github.com/KanghyuckMoon/slashfx"
repo: "KanghyuckMoon/slashfx"
license: "MIT"
stars: 69
language: "Rust"
created: "2026-12-24"
updated: "2026-12-24"
forks: 8
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1482
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136401575505772601"]
fetched_at: "2026-12-25T13:19:30.412552+00:00"
---

# slashfx

## 出来ること

- 刃の位置列と素材特性（流動性、発光、乱流など）から剣撃エフェクトをコードで描画し、透過PNGのフリップブックとJSONメタデータを生成する。組み込み素材はfire、water、lightning、crystal、light、poison、shadow、軌跡はsweep、spin、rising、falling、overhead。独自の軌跡位置やTOML設定も利用できる。

## 目的・背景

- テクスチャやBlenderシーンを使わず、数値設定からゲーム向けの剣撃エフェクトを生成する。READMEではGodot 4、Unity、その他のフリップブック再生環境での利用を案内している。

## 依存関係

- Rust 1.87以降（README記載のCLIインストール方法）。CPUで動作するソフトウェアレンダラー。

## 実行条件

- Rust 1.87以降を用意し、`git clone https://github.com/KanghyuckMoon/slashfx`、`cd slashfx`、`cargo install --path .`。生成はCPUで行い、1つのフリップブックに数秒から約30秒かかるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `slashfx flipbook --element fire --path spin --out my_slash`を実行するとPNGとJSONを出力する。Godot 4ではPNGのImport設定でProcess > Fix Alpha Borderを無効にして再インポートし、`SlashFlipbook`ノードにsheetとinfoを設定してplay()を呼ぶ。UnityではPNGのNon-Power of 2をNone、Max Sizeをシート以上、CompressionをHigh Qualityにし、Alpha Is Transparencyを無効にしてから`SlashFlipbook`にsheetとinfoを設定してPlay()を呼ぶ。

## 変更履歴

- 2026-12-25: 初回登録
