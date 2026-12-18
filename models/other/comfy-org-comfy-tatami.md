---
name: "Comfy Tatami"
genre: "other"
url: "https://huggingface.co/Comfy-Org/Comfy-Tatami"
model: "Comfy-Org/Comfy-Tatami"
license: "apache-2.0"
downloads: 37553
likes: 148
created: "2026-12-07"
updated: "2026-12-17"
flags: []
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
risk_notes: ""
sources: ["https://x.com/alexisrolland/status/2133307244985147838"]
fetched_at: "2026-12-18T03:14:41.427426+00:00"
---

# Comfy Tatami

## 出来ること

- 公式資料によると、平坦なテクスチャ画像からbase color、normal、height、roughness、ambient occlusion（AO）の5種類のPBRマップを推定する。metalnessはこのリリースでは推定しないため、金属を含む素材では別途作成が必要。作者はトップダウンのマテリアルテクスチャ向けで、シーン全体の写真には向かないと説明している。

## 目的・背景

- 作者Alexis Rollandは、Quixel MegascansのAI学習利用条件の変更とMarigold V2の公開を背景に、オープンウェイトで商用利用可能なマテリアル推定モデルを開発したと説明している。モデルカードの説明では、学習データとしてMegascansの3,543素材、MatSynthの2,869素材を使用。これらは配布者による説明であり、独立検証の結果ではない。

## 収録ファイル

- 公式モデルカードには、Qwen-Image-Edit-2509用の5つのComfy Tatami LoRA（AO、basecolor、height、normal、roughness）と、ベースモデル、Marigold V2由来のconditioning embeddingsおよびVAEの配置例がある。各マップに使うLoRA、embedding、VAEの対応表も掲載されている。モデルカードのライセンス表記はApache-2.0。

## 実行条件

- Comfy公式記事の案内では、ComfyUIは0.49.0以上、Comfy DesktopのTexture Generatorアプリは1.3.0以上。必要ファイルはモデルカードの配置例に従ってComfyUIのmodels/diffusion_models、models/embeddings、models/loras、models/vaeへ置く。GPU・メモリ要件は確認した資料では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは0.49.0以上に更新し、Template Libraryで「Comfy Tatami: Image to Material」または「Comfy Tatami: Text to Material」を探す。公式モデルカードに従って必要ファイルを配置し、画像を読み込むかプロンプトを入力して実行する。Comfy Desktopでは1.3.0以上を使い、AppsからTexture Generatorを開いて入力し「Make material」を押す。手順は作者の公式記事およびモデルカードに記載されたもの。実用上の動作・再現性は独立確認していない。

## 変更履歴

- 2026-12-18: 初回登録
