---
name: "SplatCraft"
genre: "3d-motion"
url: "https://github.com/fabianfreund/SplatCraft"
repo: "fabianfreund/SplatCraft"
license: "MIT"
stars: 23
language: "TypeScript"
created: "2026-11-18"
updated: "2026-11-22"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 9847
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindowsとLinuxは実装済みだが未テスト。macOSもApple Siliconでのテスト報告に限られる。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125824370497011765"]
fetched_at: "2026-12-30T08:45:31.939769+00:00"
---

# SplatCraft

## 出来ること

- 写真または動画を取り込み、フレーム抽出・フィルタリング、カメラ整列、Gaussian Splatの学習とライブプレビュー、エクスポートを行うデスクトップアプリ。整列できなかったフレームを示し、複数フレーム上の対応点をクリックしてCOLMAPの追加マッチを作成できる。各工程はプラグインとして構成され、同じ入力・出力を扱う別工程に差し替えられる。

## 目的・背景

- 写真・動画からローカル環境で3D Gaussian Splatを作成するためのスタジオとして公開されている。READMEはv0.1.xのearly prototypeと説明している。

## 依存関係

- README記載の外部ツールは、動画フレーム抽出のFFmpeg、カメラ整列のCOLMAP、Gaussian Splat学習のBrush。macOSではHomebrewのffmpegとcolmapを検出し、BrushはSettings → Tools & Add-onsから取得すると記載。各外部ツールは個別のライセンスを保持する。

## 実行条件

- READMEのQuick startはpnpm install後にpnpm devでElectronデスクトップアプリを起動する手順。ブラウザー上でUIのみを起動するコマンドと、headless CLIの例も掲載されている。配布ビルドとしてmacOS向けdmg、Windows向けexe、Linux向けAppImage/debを案内。macOS Apple Siliconでテスト済み、WindowsとLinuxは未テストとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してpnpm installを実行し、pnpm devでデスクトップアプリを起動する。README記載のmacOS環境ではffmpegとcolmapをHomebrewから検出し、BrushをSettings → Tools & Add-onsから取得する。

## 変更履歴

- 2026-12-30: 初回登録
