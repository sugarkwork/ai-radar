---
name: "Relight"
genre: "other"
url: "https://github.com/PredragMilovanovic/Relight"
repo: "PredragMilovanovic/Relight"
license: "unknown"
stars: 2
language: "C++"
created: "2026-11-08"
updated: "2026-11-08"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 9860
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・テスト結果・画質に関する効果は作者の説明であり、独立検証はしていない。READMEの実行条件はWindows PowerShellと最近のChromeまたはEdge（WebGL2、WebGPUは任意）。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137654833792647565"]
fetched_at: "2026-12-29T03:49:13.581072+00:00"
---

# Relight

## 出来ること

- 1枚の写真から深度を推定して、ブラウザー上で光源を動かし、推定した奥行きに沿った陰影や光の変化を表示する。写真、サンプル画像、Webカメラ画像を利用できる。平面表示、深度・法線表示、視差±13°のレイヤー状3D表示に対応するとREADMEに記載。

## 目的・背景

- 単一写真を再照明し、光源の位置や色を変えた見え方を試すツール。READMEでは、単眼深度には絶対スケールがなく、写真に写っていない物体の背後は復元できないため、背景レイヤーは推定であり3D視差を±13°に制限すると説明している。

## 依存関係

- README記載: Depth Anything V2 Smallをtransformers.jsとONNX Runtime Web経由で実行し、WebGPU（対応GPUではfp16）またはCPU上のWebAssemblyを使う。深度推定はWeb Workerで動作。C++17コアをWebAssemblyにコンパイルし、WebGL2/GLSL ES 3.0で描画する。再ビルドにはVisual Studio 2022 Build Tools、CMake 3.24以上、WebAssemblyモジュールの再ビルド時はEmscripten SDKが必要。

## 実行条件

- README記載のローカル実行条件はWindows PowerShellと最近のChromeまたはEdge（WebGL2必須、WebGPUは任意）。`powershell -ExecutionPolicy Bypass -File scripts\serve.ps1`でサーバーを起動する手順がある。READMEは写真が端末外へ送信されないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows PowerShellでリポジトリの`powershell -ExecutionPolicy Bypass -File scripts\serve.ps1`を実行し、表示されたローカルURLを最近のChromeまたはEdgeで開く。画像を選び、ランプをドラッグして位置を調整する。ダブルクリックでランプ追加、スクロールで奥行き変更、`1`〜`5`で表示モード切替。

## 変更履歴

- 2026-12-29: 初回登録
