---
name: "AInVFX Paint a plate"
genre: "video-gen"
url: "https://github.com/AInVFX/ainvfx-paintaplate"
repo: "AInVFX/ainvfx-paintaplate"
license: "Apache-2.0"
stars: 308
language: "Python"
created: "2026-10-25"
updated: "2026-12-03"
forks: 47
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 100
size_kb: 15845
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果や必要環境は作者による説明で、独立した実機検証は未実施。README本文の取得範囲にはライセンス詳細の引用がなく、利用条件の詳細はここでは確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125129793834205577"]
fetched_at: "2026-12-27T23:42:43.429018+00:00"
---

# AInVFX Paint a plate

## 出来ること

- READMEの説明では、ComfyUI上で動画ショットの一部を消去（Clean）、描画した内容の追加（Paint）、リライト（Light）を行い、編集をショット全体へ広げる。空のプレートにキーフレームを描いて煙・火・水などの流体ショットを生成する機能や、レビュー、アップスケール、SDRからHDRへの変換、各段階の書き出しも記載されている。READMEは未編集画素が元プレートと同一になると説明しているが、独立検証はない。

## 目的・背景

- READMEは、撮影済みショット（plate）にVFX編集を加え、元プレートの形式・レイヤーや未編集画素を保って書き出すための、ローカル実行型ComfyUIツールと説明している。

## 依存関係

- README記載の依存・モデル：ComfyUI v0.45.3以降、ComfyUI-LTXVideo、およびFLUX 3 Image Klein、LTX 2.5、LTX 2.3 in-outpainting IC-LoRA、LTX 2.5 SDR-to-HDR IC-LoRA（HDR機能用）、ainvfx-fluid、SeedVR2 7B（アップスケール用）。モデル一式はREADMEによると17ファイル・合計79 GB。

## 実行条件

- README記載では、NVIDIA GPUとVRAM 16 GB以上が必要で、16 GBは作者がテストした最小構成。2K超のプレートにはVRAM 96 GBを推奨。RAMは64 GB推奨、モデル用ディスク容量は79 GB。Macまたは要件を満たすGPUがない場合のRunpod利用案内もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI v0.45.3以降を導入し、ComfyUI-LTXVideoもインストールする。2. README記載のHugging Faceモデル4種の利用規約に同意し、read tokenを作成する。3. ComfyUI Managerで「AInVFX Paint a plate」とComfyUI-LTXVideoを入れるか、READMEのgit cloneとrequirements.txt導入手順を実行する。4. ComfyUIを再起動する。5. README指定の17モデル（計79 GB）をComfyUIのmodelsフォルダへ置く。get_models.pyを使う場合はHF_TOKENを設定して実行でき、--no-fluid、--no-hdr、--no-upscaleで各機能用モデルを省略可能。6. 任意でget_plates.pyを使い、サンプルプレートを取得する。手順はREADME記載で、実行確認はしていない。

## 変更履歴

- 2026-12-27: 初回登録
