---
name: "Force Field VFX in three.js"
genre: "3d-motion"
url: "https://github.com/lejrimostfa/force-field-vfx-threejs"
repo: "lejrimostfa/force-field-vfx-threejs"
license: "MIT"
stars: 41
language: "JavaScript"
created: "2026-11-07"
updated: "2026-11-30"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 96
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・画質や起動手順は独立検証していない。実行にはWebGPU対応環境が必要とREADMEに記載されている。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138241439125717086"]
fetched_at: "2027-01-01T03:01:02.649083+00:00"
---

# Force Field VFX in three.js

## 出来ること

- three.js WebGPUを使い、火炎ジェットが球状シールドに当たって表面を回り込み、減速・冷却すると煙になるリアルタイム3Dエフェクトをブラウザーで表示する。READMEによると、シミュレーションはTSLで記述したcompute shader上の3Dガスソルバーで、複数の事前コンパイル済みパスからなる。ドラッグまたは2本指操作で視点を回転し、ピンチまたはホイールでズームできる。Spaceキーでジェット、`c`キーで自動カメラを切り替え、スライダーでシミュレーションを調整する。品質はlow、med、high、ultraから切り替える。

## 目的・背景

- READMEでは、RedefineFXのNiagara force fieldに着想を得た独立したコードによる再制作と説明されている。元作品のアセット、映像、プロジェクトファイルは使用していないとのこと。

## 依存関係

- READMEに記載されたローカル起動手順は`npm install`の後に`npm run dev`を実行するもの。個別の依存パッケージやバージョンはREADMEに記載されていない。

## 実行条件

- READMEによるとWebGPUが必要で、最近のデスクトップ版ChromeまたはEdgeが最も安全な選択肢。初回読み込み時はシェーダーのコンパイルに約20秒かかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ライブデモを開くか、リポジトリを取得して`npm install`、`npm run dev`の順に実行する。README記載のローカルURLは入力資料で伏せられている。

## 変更履歴

- 2027-01-01: 初回登録
