---
name: "NX2navi"
genre: "other"
url: "https://github.com/tangerineturtle1/NX2navi"
repo: "tangerineturtle1/NX2navi"
license: "MIT"
stars: 4351
language: "C"
created: "2026-11-07"
updated: "2026-11-16"
forks: 352
open_issues: 794
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13223
archived: false
flags: ["unverified"]
risk_notes: "NX2naviは現行プロジェクトではなく、READMEはTriforceへの移行を案内している。GitHub APIのlicense値はMITだが、READMEでは追加・変更部分をall rights reservedとし、MITはベースのインポートに適用すると説明している。リポジトリ全体の利用条件はREADME記載を確認すること。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/neuronxwhite/status/2119700526371606826"]
fetched_at: "2026-11-23T21:17:46.187473+00:00"
---

# NX2navi

> 出典の確認日時: 2026-11-23 21:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Ocarina of TimeをWindows向けx86-64ネイティブアプリとしてビルドし、Vulkanレンダラーで動かすプロジェクト。最大240 fpsや無制限のフレームレート、ワイド画面、高解像度、DLSS/FSR、HDR、フレーム生成、入力リマップ、ゲームパッドのジャイロなどを記載している。READMEは60 fps以上で動作するエリアを挙げる一方、描画上の不具合や時折のクラッシュも予告している。

## 目的・背景

- READMEによると、NX2naviとTriforceは統合され、新しい作業はTriforceで続いている。NX2naviのリポジトリとリリースは旧版として保持される。Release 0.12.0では旧ランチャーがTriforce Setupを起動し、既に構築したゲームやセーブ、設定はそのまま残ると説明されている。

## 依存関係

- READMEの要件はWindows 10以降、SSE4.2対応のx86-64 CPU、RAM 16 GB、ゲーム用に約34 GBの空き容量、ランチャーとツール用に1.5 GB、Vulkan 1.3・VK_EXT_external_memory_host・VK_EXT_mesh_shader対応GPU。ゲームのダンプファイルは同梱されず、自分で適法に入手したものが必要とされる。

## 実行条件

- READMEの説明では、旧NX2naviセットアップはWindowsで動作し、`.nup`ダンプの隣でセットアップを起動する。初回はビルドツールを取得してPC上でゲームを構築し、所要時間は20〜45分。セットアップは署名されておらず、初回起動時にSmartScreenの警告が表示される。Release 0.12.0では旧セットアップの代わりにTriforce Setupへ案内される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 現在のプロジェクトを使う場合はREADMEが案内するTriforce（https://triforceproject.com）を参照する。NX2navi旧版を調べる場合、READMEは過去のリリースから`NX2navi-Setup-<version>.exe`を取得し、自分の`.nup`ダンプと同じ場所で起動する手順を記載している。手動ビルドはREADME内の`docs/README-BuildKit.md`、ソースからのビルドは`docs/building.md`を参照する。

## 変更履歴

- 2026-12-05: 初回登録
