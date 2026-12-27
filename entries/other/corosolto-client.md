---
name: "CORO SOLTO: Treta Suprema"
genre: "other"
url: "https://github.com/corosolto/client"
repo: "corosolto/client"
license: "AGPL-3.0"
stars: 265
language: "JavaScript"
created: "2026-07-17"
updated: "2026-12-27"
forks: 42
open_issues: 55
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2658212
archived: false
flags: ["unverified"]
risk_notes: "Unverified: the game and multiplayer/PWA behavior were not independently tested. README identifies multiplayer and the mobile PWA as beta features."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124835368868659445"]
fetched_at: "2026-12-27T11:39:15.360530+00:00"
---

# CORO SOLTO: Treta Suprema

## 出来ること

- Three.js製のブラウザFPS。READMEによると、ダウンロードやインストールなしでブラウザからプレイでき、ボット戦とベータ版マルチプレイを提供。モバイル向けにはタッチ操作付きのインストール可能なPWAベータがある。メニューには14マップがあり、1チームあたり1〜8体のボットを設定できる。後半の内容は元投稿に記載されているが、README本文の確認範囲では個別に確認できていない。

## 目的・背景

- ブラジルの派閥・人物を戯画化した、風刺的な独立系ブラウザFPS。READMEは、Valveとは無関係のパロディであると説明している。READMEにはAIエージェントと開発し、AI生成から始まったプロジェクトとの記載もある。

## 依存関係

- ゲーム部分はVanilla JavaScriptのES modulesと同梱されたThree.js r160を使用し、ビルド手順は不要とREADMEに記載。サイト部分はAstro、Cloudflare Workers adapter、Managed Postgresなどを使用。開発・テスト用ツールにはPlaywright、gltf-transform、meshoptimizerが記載されている。

## 実行条件

- プレイはブラウザ内で行い、ダウンロードやインストールは不要とREADMEに記載。開発者向けにはdocs/README.mdとCONTRIBUTING.mdを案内し、マルチプレイサーバーを用意せずローカルで試す場合はシングルプレイから始めるよう案内している。README記載のCIランタイムはNode 22。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プレイする場合はREADME記載の https://www.corosolto.com.br/ を開く。ローカルでマルチプレイサーバーを用意せず試す場合はシングルプレイを選ぶ。開発参加の案内はdocs/README.mdとCONTRIBUTING.md。

## 変更履歴

- 2026-12-27: 初回登録
