---
name: "Keyframes to video with MiniMax H3 (ComfyUI)"
genre: "video-gen"
url: "https://github.com/zeins76/h3-keyframe-to-video"
repo: "zeins76/h3-keyframe-to-video"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 20668
archived: false
flags: ["unverified"]
risk_notes: "README記載のH3利用条件では、米国・EU・英国・韓国での利用にMiniMaxの別途許可が必要とされている。モデルのライセンスと本リポジトリの利用条件は別途確認が必要。RTX 5090以外の実行条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/SIAxiom/status/2138201248344195204"]
fetched_at: "2026-12-31T01:45:05.318462+00:00"
---

# Keyframes to video with MiniMax H3 (ComfyUI)

## 出来ること

- ComfyUI上で、物語順に並べた静止画を使ってMiniMax H3の動画クリップを生成するワークフロー。サンプルは3枚の画像から2ショットを作り、2ショットで中間画像を共有する。READMEには全11ショットのワークフロー、15枚のキーフレーム、実際のプロンプト・長さ・seedを含む例も案内されている。

## 目的・背景

- 複数の短い動画をつなぐ際、隣接ショットで同じ画像を終端・始点として共有し、切り替わりを目立ちにくくする構成を示す。作者は作品『One Acorn a Day』の制作設定としてこの手順を紹介している。

## 依存関係

- ComfyUI 0.50.0でテストしたとREADMEに記載。カスタムノードは不要。MiniMax H3のdiffusion model、text encoder、video VAE、audio VAEが必要で、合計約38GBとされる。Turbo LoRAは高速テスト用の任意項目。各モデルファイルの配置先はREADMEに記載されている。

## 実行条件

- READMEの作者報告ではRTX 5090（32GB）で高速テスト17クリップが約14分、全11ショットの最終品質レンダーが約1時間13分。小容量GPUでは未テスト。H3の利用条件についてREADMEは、米国・EU・英国・韓国ではMiniMaxの別途許可なしに利用できないと案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIを更新し、README記載のH3モデルを所定のフォルダへ配置して再起動する。`images/`の画像を`ComfyUI/input/`へ置き、`h3-keyframe-to-video.json`をComfyUIへ読み込んで実行する。自分の画像を使う場合は物語順に3枚を設定し、各SHOTノードのプロンプトを画像間の動作に合わせ、長さを設定する。2つのショットで中間画像を共有する。READMEは高速テストを896×512・8 steps、最終レンダーを1344×768・20 stepsと案内し、完成クリップの連結例としてffmpeg concatを掲載している。作者のプロンプト上の工夫として、時間軸を記述する、画像を`<Picture 1>`/`<Picture 2>`と参照する、個数を明記する、固定カメラを指示する、背景を揃える、変形が出たらプロンプトよりキーフレーム画像を修正する、動きが複雑なら中間画像を追加する方法が挙げられている。

## 変更履歴

- 2026-12-31: 初回登録
