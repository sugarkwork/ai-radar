---
name: "ComfyUI-MOSS-Lite"
genre: "image-gen"
url: "https://github.com/k3scat/ComfyUI-MOSS-Lite"
repo: "k3scat/ComfyUI-MOSS-Lite"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3048
archived: false
flags: ["unverified"]
risk_notes: "品質・VRAM値はREADMEに記載された作者側の評価結果で、独立検証ではない。VRAM測定はRTX 5090を10 GBに制限した環境で、実際の10 GB GPUでは未試験。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/sep_is_heim/status/2137324604859601357"]
fetched_at: "2026-12-28T17:49:23.836949+00:00"
---

# ComfyUI-MOSS-Lite

## 出来ること

- MOSS-Imageで元の9Bテキストエンコーダーの代わりにLite 2Bまたは4Bを使うComfyUIノード。READMEでは、1,007件のプロンプト評価でLite 2Bの詳細正解率を87.5%、元の9B（全精度）を87.7%と報告。一方、英語テキスト正解率はLite 2Bが83.3%、9Bが89.5%。これらはREADME記載の評価結果。

## 目的・背景

- MOSS-Image本体を変更せず、テキストエンコーダーだけを小型化してGPUメモリ使用量を抑えることを目的とする非公式プロジェクト。READMEの測定では、1024×1024・4ステップ時のピークGPUメモリはLite 2B（8-bit）が8.0 GB、元の9B（4-bit）が10.2 GB。

## 依存関係

- ComfyUIおよびMOSS-Imageモデルが必要。READMEでは追加パッケージは不要と記載。配布されたLiteエンコーダー、MOSS-Imageのdiffusion modelとVAE、例示された4-step LoRAを指定フォルダーへ配置する手順がある。

## 実行条件

- READMEでComfyUI 0.50.0を使用したと記載。例示の4-step LoRAを使う場合はCFG 1、euler sampler、ManualSigmasに`1.0, 0.91, 0.717, 0.024, 0.0`を設定する。READMEのVRAM評価はRTX 5090を10 GBに制限した環境で行われ、実際の10 GBカードでは未試験。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを`ComfyUI/custom_nodes/`へcloneしてComfyUIを再起動し、README記載のエンコーダーとMOSS-Image関連モデルを指定フォルダーへ配置する。`workflow.json`を開き、自分のworkflowで`Load CLIP`を`Load MOSS Lite Encoder`に置き換える。4-step LoRA使用時はREADME記載のCFG、sampler、ManualSigmas設定も適用する。

## 変更履歴

- 2026-12-28: 初回登録
