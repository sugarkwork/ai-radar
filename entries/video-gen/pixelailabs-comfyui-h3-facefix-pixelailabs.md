---
name: "H3 Face Fix for ComfyUI (PixelAI Labs)"
genre: "video-gen"
url: "https://github.com/Pixelailabs/ComfyUI-H3-FaceFix-PixelAILabs"
repo: "Pixelailabs/ComfyUI-H3-FaceFix-PixelAILabs"
license: "MIT"
stars: 154
language: "Python"
created: "2026-11-19"
updated: "2026-11-19"
forks: 12
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 29244
archived: false
flags: ["unverified"]
risk_notes: "補正効果と処理時間はREADMEおよび投稿者側の説明に基づく。独立した実機検証は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2123814936522719457"]
fetched_at: "2026-12-26T04:07:47.537856+00:00"
---

# H3 Face Fix for ComfyUI (PixelAI Labs)

## 出来ること

- MiniMax H3で生成した動画の顔を、顔写真またはキャラクターシートを参照して補正し、元の動画へ戻すComfyUIワークフロー。READMEでは、顔の高さが基準1080pで110px以下なら全補正、180px以上なら補正せず、その間は滑らかに補正量を変える設定を説明している。

## 目的・背景

- READMEによると、MiniMax H3動画で遠くに映る顔がぼやけたり崩れたりする問題を対象とし、近景の顔はそのまま残す設計。効果の説明は作者側の記述で、独立検証は未確認。

## 依存関係

- ComfyUI 0.45.0以上が必要。README記載の追加ノードパックはComfyUI-H3-FaceRefine、MaskVidExperiments、ComfyUI-VOSR2、ComfyUI-KJNodes、ComfyUI-VideoHelperSuite、ComfyUI-Impact-Subpack。VOSR2モデルは初回実行時に約7GBをダウンロードすると記載。ほかにH3、LoRA、Qwen系テキストエンコーダー、VAE、SAM 3.1、顔検出モデルなどを指定フォルダーへ用意する手順がある。

## 実行条件

- README記載では、追加Pythonパッケージは不要。RTX 5090（32GB）で1080p動画10秒あたり約4分という処理時間は作者側の測定値。初回はVOSR2モデルのダウンロードで時間が増えると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI ManagerのCustom Nodes ManagerからGit URLで本リポジトリを導入してComfyUIを再起動するか、`ComfyUI/custom_nodes`でリポジトリをcloneする。README記載の追加ノードパックとモデルを用意し、`example_workflows/PixelAI_H3_FaceFix.json`をComfyUIに読み込む。完成済みH3動画と顔参照画像を入力し、対象の顔（`largest_face`または`smallest_face`、必要ならFace number）を選んで実行する。出力先は`ComfyUI/output/`。

## 変更履歴

- 2026-12-26: 初回登録
