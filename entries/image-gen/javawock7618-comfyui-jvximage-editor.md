---
name: "ComfyUI-jvXimage-editor"
genre: "image-gen"
url: "https://github.com/javawock7618/ComfyUI-jvXimage-editor"
repo: "javawock7618/ComfyUI-jvXimage-editor"
flags: ["unverified"]
risk_notes: "モデル別の実際の導入要件や追加依存パッケージは取得範囲では確認できない。"
stars: 1
forks: 2
open_issues: 0
size_kb: 269
language: "Python"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ner0__chan/status/2134434853919859011"]
fetched_at: "2026-12-21T14:12:32.607678+00:00"
---

# ComfyUI-jvXimage-editor

## 出来ること

- READMEによると、BBoxを使った部分編集、参照画像の配置、シーンの調和処理、顔の詳細化、テキスト配置、色調整が可能。MiniMax-H3-Image、Qwen-Image-2.1、FLUX 3 Image Klein、Ideogram 4.6 dev用のバックエンドを掲載。バックエンド未接続時はキャンバス合成のみのモードを提供する。

## 目的・背景

- 作者はプロンプト入力を抑えた視覚的な画像編集を目的としている。モデル固有処理をバックエンドに分離し、共通の編集画面から利用する設計。

## 依存関係

- ComfyUIのカスタムノード。モデル利用時は対応するモデル、CLIP、VAEをバックエンドに接続する構成。MiniMax-H3の3D角度推論には任意のvl_clip（Qwen3-VL）が記載されている。追加パッケージの一覧は取得範囲では不明。

## 実行条件

- READMEはv0.1.0を対象とし、バックエンドごとに解像度の倍数や参照画像数の上限が異なる。未接続のCanvas Onlyでは拡散処理を使わない。OSとハードウェアの最低要件は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI上で目的のjvX Backendノードを選び、モデル・CLIP・VAEを接続する。JVX_IMG_BACKENDを編集ノードにつなぎ、キャンバス上でBBoxと編集内容を設定して実行する。READMEでは接続先に応じて推奨設定とBBox処理方式を自動選択すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
