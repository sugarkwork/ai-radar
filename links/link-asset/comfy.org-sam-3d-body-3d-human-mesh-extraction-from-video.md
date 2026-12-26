---
name: "SAM 3D Body: 3D Human Mesh Extraction From Video"
genre: "link-asset"
url: "https://comfy.org/hub/workflows/sam-3d-body-human-mesh-from-video/"
pricing: "paid"
pricing_detail: "Comfy Cloudで実行する場合は有料Cloudプランとクレジットが必要。ページ上でサインインが必要と表示。"
signup_required: true
flags: []
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2136623276545741025"]
fetched_at: "2026-12-26T02:20:39.212398+00:00"
---

# SAM 3D Body: 3D Human Mesh Extraction From Video

## 目的

- 動画から人物の3Dボディメッシュと姿勢データを生成するComfyワークフロー。

## 何ができるか

- ページ掲載のグラフは動画を切り出し、SAM 3.1で追跡、RT-DETRで人物検出、MoGeで視野角を推定した後、SAM 3D Bodyで姿勢を推定・平滑化する構成。BuildPoseFileとSave3DAdvancedでGLBのアニメーションメッシュを保存し、SAM3DBody_RenderとCreateVideoでメッシュを元動画に重ねたMP4を生成する。ページの入力説明では、対象クラスは既定値person、動画は1人を含むものが案内され、クリップ長は0.5〜30秒。記載内容は配布元ページ上の説明とグラフ設定であり、独立した動作検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 配布ワークフローJSON自体のライセンスは、公式ページ・配布JSON・確認した公式規約で明記を確認できず。ワークフロー内のSAM 3.1モデルについてはSAM License（2025-11-19更新）。SAM 3D BodyのモデルについてもSAM Licenseと記載。これらのモデル条件をワークフローJSON全体や他の同梱モデルへ適用できるとは確認できない。fetched_at: 2026-12-26（出典: https://huggingface.co/Comfy-Org/sam3.1）
商用利用: 配布ワークフローJSON自体の商用利用条件は確認できず。SAM 3.1およびSAM 3D BodyモデルについてはSAM Licenseが記載され、SAM Materialsの利用・複製・配布・改変を許諾するが、再配布時は同ライセンス条件に従いライセンス文の同梱が必要。作品利用とモデル素材の再配布は別条件であり、他のモデルやワークフローJSONへの適用は確認できない。fetched_at: 2026-12-26（出典: https://github.com/facebookresearch/sam-3d-body/blob/main/LICENSE）
クレジット表記: ワークフローJSON自体について、クレジット掲載の要否・指定表記は確認できず。SAM Materialsについては、利用した研究成果を出版する場合にSAM Materialsの使用を明記する条件がある。これは一般的なクレジット掲載条件とは区別される。fetched_at: 2026-12-26（出典: https://github.com/facebookresearch/sam-3d-body/blob/main/LICENSE）
対応ファイル形式: 配布対象のワークフローはJSON形式。ワークフロー内のモデル出力設定にはGLBが指定され、動画出力はページ上でMP4と説明されている。後二者は生成出力形式であり、配布ワークフロー素材の形式ではない。対応版の指定は確認できず。fetched_at: 2026-12-26（出典: https://comfy.org/hub/workflows/sam-3d-body-human-mesh-from-video/）

## 料金

- Comfy Cloudで実行するには有料Cloudプランとクレジットが必要とページに記載。

## 登録の要否

- ページで実行するにはサインインが必要と表示される。

## 変更履歴

- 2026-12-26: 初回登録
