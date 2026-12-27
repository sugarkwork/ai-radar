---
name: "TRELLIS Studio"
genre: "other"
url: "https://github.com/yoslo59/TRELLIS-Studio"
repo: "yoslo59/TRELLIS-Studio"
license: "MIT"
stars: 466
language: "Python"
created: "2026-11-04"
updated: "2026-12-18"
forks: 50
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 83144
archived: false
flags: ["unverified"]
risk_notes: "投稿抜粋にはTRELLIS Studioの名称や対応するリンクがなく、投稿内の20件のどの項目を指すかは確認できない。README記載の機能・デモは作者側の説明で、独立した動作確認ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Dadiefz/status/2131454058032718057"]
fetched_at: "2026-12-27T16:35:17.021353+00:00"
---

# TRELLIS Studio

## 出来ること

- READMEによると、参照画像からテクスチャ付きのキャラクター、プロップ、建築物などの3D素材を生成し、形状やマテリアルを調整して、ヒューマノイドやクリーチャーにリグを設定できる。Blender、Unity、Unreal Engineへの書き出しを案内している。

## 目的・背景

- Microsoft TRELLIS.2とUniRigを基盤にした、ローカル環境向けのコミュニティアプリとして説明されている。

## 依存関係

- 機能やプロファイルにより要件が異なる。READMEはWindows Setupとソース導入、モデル規約の確認を案内している。LinuxのHi3Dプレビュー手順ではUbuntu 24.04 x86_64、CUDA 13.0対応NVIDIAドライバー、Node.js 22以降とnpm、記載されたLinuxシステムツールを指定。Low Poly・Hi3DプロファイルではBlender 5.2 LTSが必要とされる。

## 実行条件

- 配布されるSetup実行ファイルはWindows x64向け。Linuxはソース導入のプレビューとして記載され、ネイティブUbuntuでのGPUテストは未完了。Hi3Dプレビューのテクスチャ付きGLB書き出しは、Ubuntu 24.04のWSL2上でRTX 4070 Ti 12 GBを使ってテストしたとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは最新リリースからSetupを取得し、SHA256SUMS.txtで実行ファイルを確認する。GPU・ドライバー・ディスク容量を確認し、必要な生成プロファイルとモデル規約を確認してから、Createの「Start with a goal」で画像に合うプロファイルを選ぶ。生成を使わず、WorkshopにGLBを読み込む使い方もREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
