---
name: "DeepSeek-chan 3D Motion Playground"
genre: "3d-motion"
url: "https://github.com/banipest/deepseek-chan-3d"
flags: ["unverified"]
risk_notes: "Blender・Python・ブラウザーの対応バージョンは添付READMEでは不明。"
repo: "banipest/deepseek-chan-3d"
stars: 20
forks: 1
open_issues: 1
size_kb: 14409
language: "Python"
created: "2026-12-12"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133464716756545848"]
fetched_at: "2026-12-25T06:21:40.891607+00:00"
---

# DeepSeek-chan 3D Motion Playground

## 出来ること

- READMEによると、Blender Pythonでアニメ調キャラクターを手続き的に生成し、16ボーンのリグでIdle・Walk・Runを補間できる。Three.jsのビューアーではマウスやタッチで歩行速度、視線、カメラを操作できる。圧縮GLBと描画用ライブラリを同梱している。

## 目的・背景

- 作者はGPT-6.3 Astraの3Dモデリング能力を試すため、3面図からBlender Pythonで形状を生成し、反復調整したと説明している。

## 依存関係

- モデル生成にはBlender Python（bpy）を使用。ビューアーにはThree.js、GLTFLoader、DRACOLoaderを同梱し、Draco WASMデコーダーを使用する。READMEでは外部CDNへの依存はないとされている。

## 実行条件

- 静的ビューアーはPython 3のHTTPサーバーで配信できる。デスクトップではマウス、モバイルではタッチ操作が案内されている。コードと生成3D素材はMIT、同梱の第三者ライブラリはThree.jsがMIT、DracoがApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: リポジトリで生成された3D素材はMIT License。（出典: https://github.com/banipest/deepseek-chan-3d）
商用利用: リポジトリ内の生成3DアセットはMIT。作品への商用利用、改変、販売、再配布を許可。コピーまたは実質的な部分を配布する場合は著作権表示と許諾文を同梱。第三者ライブラリは各ライセンスに従う。（出典: https://github.com/banipest/deepseek-chan-3d/blob/main/LICENSE）
クレジット表記: 生成3Dアセットのコピーまたは実質的な部分には著作権表示とMIT許諾文の同梱が必要。作品内やクレジット欄への作者名掲載の指定は確認できない。（出典: https://github.com/banipest/deepseek-chan-3d/blob/main/LICENSE）
対応ファイル形式: ビューアー用のDraco圧縮GLBが `docs/deepseek-locomotion.glb` に含まれ、Idle・Walk・Runを収録。（出典: https://github.com/banipest/deepseek-chan-3d）

## 最短手順

- リポジトリのルートで `python3 -m http.server 8000 --directory docs` を実行し、ブラウザーで `http://localhost:8000` を開く。マウスを画面中心から離すと歩行・走行速度が変化する。ドラッグでカメラを回し、ホイールで拡大・縮小する。

## 変更履歴

- 2026-12-25: 初回登録
