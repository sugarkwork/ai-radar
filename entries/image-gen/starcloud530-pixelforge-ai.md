---
name: "PixelForge"
genre: "image-gen"
url: "https://github.com/starcloud530/pixelforge-ai"
repo: "starcloud530/pixelforge-ai"
license: "unknown"
stars: 4
language: "Rust"
created: "2026-10-18"
updated: "2026-11-30"
forks: 0
open_issues: 21
commits_30d: 35
commit_cadence: "daily"
commits_90d: 91
size_kb: 2349
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120230012796477441"]
fetched_at: "2026-11-30T07:37:20.738153+00:00"
---

# PixelForge

## 出来ること

- READMEでは、AIエージェントやスクリプトからインデックス付きピクセルグリッドに描画し、レイヤーやアニメーションフレームを編集して、スプライトシートとアトラスJSONを出力できると説明されています。CLIから新規プロジェクト作成、プレビュー、再生を行う例も掲載されています。

## 目的・背景

- AIエージェントやスクリプトで扱える、ピクセルアート向けのCLIおよびスタジオとして紹介されています。

## 依存関係

- READMEに実行時の外部依存関係の記載はありません。開発・テスト手順にはRustのCargoコマンドが示されています。

## 実行条件

- README記載のインストーラーはmacOS、Windows、Linux向けで、インストール先は`~/.pixelforge/bin`です。各OSでの実際の動作は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、インストール後に`pixelforge --version`で確認し、`pixelforge new --width 16 --height 16 --output hero.json`でプロジェクトを作成、`pixelforge preview --project hero.json --scale 4`でプレビュー、`pixelforge play --project hero.json`で再生します。

## 変更履歴

- 2026-12-04: 初回登録
