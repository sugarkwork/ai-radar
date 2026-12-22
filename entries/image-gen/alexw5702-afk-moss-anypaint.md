---
name: "ComfyUI MOSS AnyPaint"
genre: "image-gen"
url: "https://github.com/alexw5702-afk/moss-anypaint"
repo: "alexw5702-afk/moss-anypaint"
stars: 3
forks: 1
open_issues: 1
size_kb: 21141
language: "Python"
created: "2026-11-13"
updated: "2026-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AQurub/status/2122063875092984276"]
fetched_at: "2026-12-21T12:35:57.760117+00:00"
---

# ComfyUI MOSS AnyPaint

## 出来ること

- MOSS-Image-Base向けのインペインティング、アウトペインティング、混合編集をComfyUIノードで構成する。白いマスク領域と追加余白を生成対象とする。READMEは黒い領域を保持すると説明するが、元投稿はデコード時に非マスク画素が変化し得ると指摘している。画素単位の完全一致は未確認。

## 目的・背景

- 画像の一部の編集と画角の拡張を同じリクエストで扱うためのコミュニティ製ノード。商品写真の再構図などが用途候補。

## 依存関係

- MOSSネイティブ対応のComfyUI、MOSS Image Base、Qwenテキストエンコーダー、Flux2 VAE、AnyPaint LoRA、Base 8-step DMD2 LoRAが必要。モデルの指定ファイル名と配置先はREADMEに記載。

## 実行条件

- MOSS対応の現行ComfyUIビルドを使用する。元投稿はCUDA GPUが必要と述べている。添付READMEにはGPU要件や必要VRAMの明記がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/alexw5702-afk/moss-anypaint` を実行する。ComfyUIを再起動し、README指定のモデルを配置する。`moss_anypaint_workflow.json` をComfyUIへドラッグする。Load Imageの画像とMASKをAnyPaint Prepareへ接続し、Prepare・CLIP・VAEをAnyPaint Encodeへ接続する。モデル側ではLoad LoRAの後、KSamplerの前にAnyPaint Model Patchを置く。局所編集では余白をゼロにし、拡張する側に余白を設定する。

## 変更履歴

- 2026-12-22: 初回登録
