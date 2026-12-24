---
name: "ComfyUI-H3-Image-EasyFix"
genre: "image-gen"
url: "https://github.com/PedroMarinhoDev/ComfyUI-H3-Image-EasyFix"
repo: "PedroMarinhoDev/ComfyUI-H3-Image-EasyFix"
license: "Apache-2.0"
stars: 83
language: "Python"
created: "2026-11-19"
updated: "2026-11-19"
forks: 8
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 10283
archived: false
flags: ["unverified"]
risk_notes: "粒状感を抑える効果は作者の説明と掲載例に基づくもので、独立した実機検証は未確認。64 MPは作者のテストで動作したとの記載があるが、それより大きいサイズは未テスト。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aiaicreate/status/2123317575832760757"]
fetched_at: "2026-12-24T20:43:14.036782+00:00"
---

# ComfyUI-H3-Image-EasyFix

## 出来ること

- MiniMax-H3-Image向けのSteeringノード、Re-Noise Samplerノード、最大256 MPの解像度選択ノードをComfyUIで利用できます。READMEには各ノードの設定項目とテキストから画像を生成するワークフローが記載されています。粒状感のある細部を改善するという効果は作者の説明です。

## 目的・背景

- READMEによると、通常のテキストからの画像生成では肌、毛皮、石などの細かい質感に粒状の模様が出ることがあり、SteeringとRe-Noise Samplerで改善を試みています。

## 依存関係

- MiniMax-H3-ImageをサポートするバージョンのComfyUIが必要です。付属ワークフローでは、利用者が用意したH3 Imageモデル、テキストエンコーダー、VAEの各ファイルをローダーに指定します。

## 実行条件

- README掲載のワークフローは16 MP、Steering strength 0.7（step 0）、Re-Noise SamplerのRNmid、s_noise 0.95、euler_ancestralを設定しています。モデル、テキストエンコーダー、VAEのファイルは別途指定します。H3 Imageは4〜20 MP向けに学習されているとの説明があり、64 MPは作者のテストで動作、より大きいサイズは未テストです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの`workflows/H3 Image EasyFix - T2I.json`を開き、3つのローダーに手元のH3 Imageモデル、テキストエンコーダー、VAEを指定します。Steeringをstrength 0.7・step 0にし、Re-Noise SamplerをRNmid・s_noise 0.95・euler_ancestralに設定したテキスト画像生成ワークフローが掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
