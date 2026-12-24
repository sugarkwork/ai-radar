---
name: "web-ocean"
genre: "3d-motion"
url: "https://github.com/Noniv/web-ocean"
repo: "Noniv/web-ocean"
license: "MIT"
stars: 1347
language: "HTML"
created: "2026-10-16"
updated: "2026-10-17"
forks: 178
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 714
archived: false
flags: ["unverified"]
risk_notes: "2560×1440でのGPU時間はREADME作者によるRTX 5070 Ti上の報告で、独立測定ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136028356365762708"]
fetched_at: "2026-12-24T17:31:44.648370+00:00"
---

# web-ocean

## 出来ること

- READMEによると、WebGPUでリアルタイムに海面と空を描画する。波、白波、太陽の反射、雲を含み、フリーカメラで移動できる。設定パネルでは風、うねり、泡、太陽、雲、露出などを調整できる。

## 目的・背景

- READMEでは、Claude Codeを使ってWebGPUの海洋レンダラーを制作した経緯を作者が説明している。雲についてのフィードバックを受け、ボリューム雲から平面レイヤーへ変更し、雲の縁のエイリアシングも修正したとのこと。

## 依存関係

- 配布HTMLは自己完結型で、外部エンジンや描画ライブラリを使わないとREADMEに記載されている。ソースから起動する場合はnpm installを実行する。

## 実行条件

- WebGPU対応の新しいChromeと、ある程度性能のあるGPUが必要。配布HTMLはブラウザーで直接開ける。ノートPCではChromeに専用GPUを割り当てるようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、`ocean.html`をChromeで開く。キャンバスをクリックしてマウスを捕捉し、WASDで移動、マウスで視点を操作する。Hキーで設定パネルを開く。

## 変更履歴

- 2026-12-24: 初回登録
