---
name: "Studio5090"
genre: "video-gen"
url: "https://github.com/Studio5090/ComfyUI-Studio5090-Utils"
repo: "Studio5090/ComfyUI-Studio5090-Utils"
license: "MIT"
stars: 8
language: "JavaScript"
created: "2026-11-13"
updated: "2026-12-18"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1237
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2122683676169589160"]
fetched_at: "2026-12-23T01:43:32.466641+00:00"
---

# Studio5090

## 出来ること

- READMEでは、ComfyUI上でCasting・Create・RENDERの3系統のワークフローを提供すると説明されています。Castingはキャラクター、声、アクセント、カメラ上のオーディション、CreateはFLUX.2やQwenを使った画像・キャラクターシート・複数角度の作成、RENDERは画像や音声からLTX-2.3またはLTX-2.5で動画を作る用途です。これらの機能説明はREADME記載内容で、独立した実機検証ではありません。

## 目的・背景

- READMEは、VFXアーティストAlan Rosenfeldが設計したComfyUIワークフロー集と説明しています。既存の画像・音声・動画ツールを、映像制作の「cast it, create it, render it」という流れにまとめる構成です。

## 依存関係

- ComfyUIが必要です。READMEの初回手順では、ComfyUI Managerから不足するカスタムノードを導入し、ワークフローが要求するモデルをダウンロードするよう案内しています。例として、プロンプト生成用のqwen3.5_9b_int8_convrot.safetensorsをComfyUI/models/text_encoders/に置く手順が記載されています。

## 実行条件

- READMEによると、Studio5090 v2.0はComfyUI DesktopのModern Node Designを有効にした環境で構築・テストされています。READMEはRTX 3070・8 GBカードでの実行時間なども記載していますが、これらは作者による報告であり、ここでは独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ReleasesページからSTUDIO5090.zipを取得し、ComfyUIのoutputフォルダーへ展開して、README指定のComfyUI/output/STUDIO5090/STUDIO5090/配置にします。
2. Studio5090-UtilsリポジトリをComfyUI/custom_nodes/へ配置します。READMEはgit cloneによる方法と、CodeからZIPを取得して展開する方法を示しています。
3. ComfyUIを完全に再起動します。
4. templates/product_workflows/CASTING_TEMPLATE.jsonをComfyUIで開き、ComfyUI Managerで不足ノードを導入して再起動し、不足モデルを取得します。
5. README記載のComfyUI設定を確認してCastingワークフローを実行します。

## 変更履歴

- 2026-12-23: 初回登録
