---
name: "3D Character & Mocap Pipeline"
genre: "3d-motion"
url: "https://github.com/henney1000/3d-character-mocap-pipeline"
repo: "henney1000/3d-character-mocap-pipeline"
license: "MIT"
stars: 71
language: "HTML"
created: "2026-12-10"
updated: "2026-12-11"
forks: 15
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1255
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値、実行環境での動作、無料枠や外部サービスの条件は独立確認していない。Gemini上の手順と機能はREADMEの作者による説明で、実用性・再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131396087252426966"]
fetched_at: "2026-12-27T16:33:28.281270+00:00"
---

# 3D Character & Mocap Pipeline

## 出来ること

- 2Dキャラクター案からリグ付きGLBを作るワークフローを掲載。Mixamo FBXのモーションリターゲット、TポーズからAポーズへの腕補正、武器側の自動ミラー設定、任意のVerlet布・尻尾物理ベイク、Meshopt/WebP圧縮、GLBのクリップやボーン等の検査を含む。ブラウザー用の武器ソケット調整器では、アニメーション再生・スクラブ、位置・回転・スケール調整と値のコピーを行う構成。これらはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- モバイルゲーム向けキャラクターの作成・モーション調整・GLB最適化を一連の手順にまとめ、AIエージェント環境またはローカルPCから実行することを目的としている。READMEはGemini App上での実行や小容量・モバイル向け性能も説明するが、その実績値や動作条件は独立確認されていない。

## 依存関係

- ローカルランナーの前提としてBlender 4.2 LTS以上、Python 3.10以上、Node.js 18以上、glTF-Transform CLIを記載。Mixamo FBXを使う場合はMixamoアカウントも必要と説明。画像からの3D生成にはHunyuan3D系または外部のWebサービスを使う選択肢が記載されている。

## 実行条件

- READMEにはWindows、macOS、Linux向けのローカルランナー手順がある。ローカル3D生成はモデルと設定によりNVIDIA GPU・VRAM条件が異なると説明されている。HF_TOKENを使うクラウド経路や外部Webサービス経路も記載されるが、無料枠・利用条件はREADMEの記述であり独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、前提ソフトを用意する。生成済みのキャラクターGLBとクリップ設定を `scripts/run_local_pipeline.py` に渡し、必要に応じて武器GLB、調整器HTML出力、物理対象ボーンを指定する。README例では `--input-glb`、`--config`、`--output-glb`、`--weapon-glb`、`--tuner-html` を指定している。コマンド例の再現性は未確認。

## 変更履歴

- 2026-12-27: 初回登録
