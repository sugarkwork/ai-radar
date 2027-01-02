---
name: "Folio: iPhone Duo向けポップアップ絵本"
genre: "3d-motion"
url: "https://github.com/giaBaoJS/folio-popup-book"
repo: "giaBaoJS/folio-popup-book"
license: "MIT"
language: "TypeScript"
created: "2026-10-09"
updated: "2026-10-09"
commit_cadence: "stale"
size_kb: 30423
archived: false
stars: 7
forks: 0
open_issues: 0
commits_30d: 0
commits_90d: 1
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130120178402799897"]
fetched_at: "2027-01-02T05:59:52.233960+00:00"
---

# Folio: iPhone Duo向けポップアップ絵本

## 出来ること

- iPhone Duo向けのインタラクティブなポップアップ絵本アプリ。端末を開く動きに合わせて本が開き、紙のパーツが立ち上がる。ポータルへ進むと次章へ連続してカメラ移動し、最後の章から本へ戻る構成。

## 目的・背景

- 折りたたみ端末のヒンジ動作と章をめぐる絵本体験を組み合わせた作品。READMEではシーンをBlender Python、絵をSkia描画コード、効果音を合成スクリプトで生成すると説明している。

## 依存関係

- アプリ実行にはExpo、React Native Skia、WebGPU、ネイティブのヒンジモジュールなどを使用。素材再生成にはBlender 5.2、Pythonのnumpy、ヘッドレスレンダラー用Nodeが必要。

## 実行条件

- README記載の要件はmacOS、Xcode、iOS 27.1シミュレーターランタイム、bun、CocoaPods。ネイティブモジュールを使うためExpo Goではなくdevelopment buildが必要。シーン再生成はmacOS上のBlender 5.2をPATHに設定して実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`bun install`、`bunx expo prebuild --platform ios`、`bun run ios`の順に実行。章シーンの再生成はBlender 5.2と依存条件を満たしたうえで`bun run scenes -- [--only woods,attic] [--no-preview]`。章の構築方法は`tools/SCENE_GUIDE.md`を参照。

## 変更履歴

- 2027-01-02: 初回登録
