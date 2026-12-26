---
name: "MOSS Image Mini Encoder"
genre: "image-gen"
url: "https://github.com/1cyberlangke1/moss-image-mini-encoder"
repo: "1cyberlangke1/moss-image-mini-encoder"
license: "Apache-2.0"
stars: 17
language: "Python"
created: "2026-10-29"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 15640
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるGTX 1650での生成時間、2GB VRAMで1344×1792を生成したという報告、およびW6A8版の構成は、添付READMEでは確認できない。READMEに記載がないことをもって誤りとは判断していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2133112565492248819"]
fetched_at: "2026-12-26T05:14:21.121219+00:00"
---

# MOSS Image Mini Encoder

## 出来ること

- MOSS-Imageの既定の9Bテキストエンコーダーを、Qwen3.5の0.8B・2B・4Bモデルと投影アダプターで置き換える構成を提供する。ComfyUI用のMossCLIPLoaderノードも含み、READMEによればCLIP出力を標準のCLIPTextEncodeノードへ接続できる。

## 目的・背景

- READMEは、9Bテキストエンコーダーによるコンシューマー向けGPUのVRAM負荷を下げる目的を説明している。生成品質や速度についての数値はREADME内の条件付き比較として扱い、投稿のGTX 1650計測・2GB VRAM報告は別途確認できていない。

## 依存関係

- READMEの導入手順はComfyUIのcustom_nodes配下へのリポジトリ配置と、Qwen3.5の学生モデル重みおよび対応するsafetensors形式のアダプター配置を案内している。

## 実行条件

- READMEのバッジにはPython 3.11以上、ComfyUI 0.42.0以上とある。アダプターは学生モデルのサイズに合わせる必要があり、異なるサイズ間では混用できないとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/下へ配置してComfyUIを再起動する。2. READMEの指定に従い学生モデル重みをComfyUI/models/text_encoders/へ、対応アダプターをComfyUI/models/moss_encoder_adapters/へ置く。3. ワークフローのCLIPLoaderをMossCLIPLoaderに置き換え、clip_name、type="moss_image"、adapterを設定してCLIP出力をCLIPTextEncodeへつなぐ。

## 変更履歴

- 2026-12-26: 初回登録
