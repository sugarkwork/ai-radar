---
name: "Oficina CAM"
genre: "other"
url: "https://github.com/gitalexcampos/oficina-cam"
repo: "gitalexcampos/oficina-cam"
license: "MIT"
stars: 46
language: "JavaScript"
created: "2026-11-30"
updated: "2026-12-28"
forks: 9
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 158935
archived: false
flags: ["unverified"]
risk_notes: "4軸加工はREADMEでexperimentalとされ、連続回転にはG93逆時間送りが必要。切削前にコントローラー、治具寸法、ワークオフセット、工具クリアランスの確認が必要とREADMEに記載。投稿文のG-code対応は一部のみで、READMEには追加の対応コントローラーも記載されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137362604578504865"]
fetched_at: "2026-12-28T03:09:02.965169+00:00"
---

# Oficina CAM

## 出来ること

- 3軸CNCミリングで複数部品の配置、面出し、ポケット荒加工、穴あけ、曲面仕上げに対応。インデックス式4軸（3+1）と連続4軸加工は実験的機能。彫刻・レリーフ、加工シミュレーション、治具や工具の干渉確認もREADMEに記載されている。STL、OBJ、STEP、IGES、DXF、SVG、PNG、JPEGを読み込み、編集可能な`.ofcam`プロジェクトを保存できる。G-code出力先としてMach3/4、GRBL 1.1、LinuxCNC、FluidNC、DDCS各版、MASSO G3、Estlcamなどが記載されている。

## 目的・背景

- 3軸および4軸CNCミリング向けのオープンソースCAM。ブラウザーまたはWindows、macOS、Linuxのデスクトップでツールパスを計画、シミュレーション、出力する。READMEによればWeb、portable、desktop版はRust計算エンジンをWebAssemblyにコンパイルして共有する。

## 依存関係

- 開発手順ではNode.js 24を使用し、リポジトリルートで`npm ci`を実行する。READMEはWeb、portable、desktop版で共有するRust計算エンジンを記載している。

## 実行条件

- ブラウザー版はREADME掲載のWebアプリから利用でき、デスクトップ版はWindows、macOS、Linux向け。開発起動手順は`npm ci`の後に`npm start`を実行し、`localhost:4173`を開く。4軸加工は実験的で、連続回転にはG93逆時間送りが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合はNode.js 24を用意し、リポジトリルートで`npm ci`、続けて`npm start`を実行して`localhost:4173`を開く。通常利用はREADMEの「Open in browser」からブラウザー版を開く。

## 変更履歴

- 2026-12-28: 初回登録
