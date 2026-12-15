---
name: "P-Q-Image-2.1-Remove-Object-Comfy"
genre: "image-gen"
url: "https://huggingface.co/PrunaAI/P-Q-Image-2.1-Remove-Object-Comfy"
model: "PrunaAI/P-Q-Image-2.1-Remove-Object-Comfy"
license: "other"
flags: ["unverified"]
risk_notes: "unverified。配布者が説明する効果や手順の実用性・再現性は独立検証していない。Qwen RESEARCH LICENSE AGREEMENTの利用制限が適用され、6/8ステップ版には別途PrunaAIの蒸留LoRAも必要で、その条件も確認すること。"
downloads: 0
likes: 22
created: "2026-11-10"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2121288732963709323"]
fetched_at: "2026-12-15T07:13:49Z"
---

# P-Q-Image-2.1-Remove-Object-Comfy

## 出来ること

- Qwen-Image-2.1用の物体除去LoRAとComfyUIワークフローを収録。配布者の説明では、マスクまたは指示文で指定した物体を除去し、背後を補完する用途。6または8ステップ版では対応する蒸留LoRAと組み合わせて使用する。記載された効果は配布者の説明であり、独立検証していない。

## 目的・背景

- PrunaAIが公開する物体除去用LoRAのComfyUIエクスポート。モデルカードは、指定した物体を除去し他の画像領域を保つ用途と説明している。配布者は、マスク範囲によって隣接物も除去される場合や、補完領域のテクスチャが周囲と異なる場合があると記載している。

## 収録ファイル

- 6ステップ、8ステップ、ベースモデル用の物体除去LoRA、ComfyUIワークフロー、サンプル、precise_removal_outlineカスタムノードを収録。6/8ステップ版にはPrunaAI/P-Q-Image-2.1-Comfyの対応する蒸留LoRAも必要。

## 実行条件

- ネイティブQwen-Image-2.1対応版のComfyUIが必要。ベースモデル、テキストエンコーダー、VAE、選択した版に対応する除去LoRAと蒸留LoRAを指定フォルダーに配置する。配布者の手順ではprecise_removal_outlineをcustom_nodesへコピーし、同梱requirements.txtのopencv依存をComfyUIのPython環境へ導入して再起動する。ベースモデル版は40ステップと記載。Qwen RESEARCH LICENSE AGREEMENTと蒸留LoRAの利用条件を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順では、Qwen-Image-2.1対応版ComfyUIを用意し、必要なモデルとLoRAを配置してカスタムノードを導入する。6または8ステップ用JSONワークフローをComfyUIで開いて入力画像を指定する。任意でMaskEditorで対象を塗るか、マスクファイルを読み込む。Precise Removal Outlineノードに除去対象を記述して実行する。配布者はremoval_strength 0.7を案内し、除去し残しがあればseedを変える方法も示している。マスクに保持対象が含まれると周辺物も除去される場合があり、補完領域の質感が周囲と異なることがある。

## 変更履歴

- 2026-12-15: 初回登録
