---
name: "BYOMocap"
genre: "3d-motion"
url: "https://github.com/aigengame/BYOMocap"
repo: "aigengame/BYOMocap"
license: "MIT"
stars: 26
language: "Python"
created: "2026-12-04"
updated: "2026-12-26"
forks: 4
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 57062
archived: false
flags: ["unverified"]
risk_notes: "README記載の処理時間、VRAM、精度指標などは作者による実行報告。独立した再現確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/nagi_aiwatch/status/2131018422255554886"]
fetched_at: "2026-12-28T01:00:56.171622+00:00"
---

# BYOMocap

## 出来ること

- 生成動画または実写の人物動画から3Dモーションを抽出し、ゲームキャラクターにリターゲットしてglTF 2.0アニメーションを出力する。READMEはComfyUIのノードグラフと宣言型CLIの2つの実行方式を案内し、FBX/Mixamo向けリターゲッターも記載している。README記載の8 GB RTX 4060 Laptopでの処理時間・出力評価は作者の報告。

## 目的・背景

- モーションキャプチャースーツやスタジオを使わず、生成動画や実写動画からゲーム向け3Dモーションを作ることを目的としている。READMEは、動画生成用の仮想パフォーマー「Jet」を介して動画生成と3Dモーション抽出をつなぐ設計を説明している。

## 依存関係

- READMEに挙げられている構成要素は、動画生成バックエンド（telaまたはComfyUI等）、3Dモーション抽出バックエンド（GEM-SOMAまたはFlowHMR + WiLoR）、Blender 5.2、Python 3.10–3.12。実際に必要となる依存パッケージの全一覧は、提示されたREADME抜粋からは確認できない。

## 実行条件

- READMEは8 GB以上のCUDA GPUまたはColabのGPU、およびBlender 5.2を実行環境として案内している。telaをColabで使う構成はREADME上で未実機テストとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の概要手順は、Jetのキーフレーム画像または人物動画を入力し、動画生成・超解像などの処理を経て、3D HMRでモーションを抽出し、Blender経由でキャラクター向けglTF 2.0アニメーションを出力する流れ。具体的なCLIコマンドや設定値はREADMEが参照するCLIガイド等に記載されているが、この候補で提示された本文抜粋には含まれていない。

## 変更履歴

- 2026-12-28: 初回登録
