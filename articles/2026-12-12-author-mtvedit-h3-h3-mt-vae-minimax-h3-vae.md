---
name: "MTVEdit-H3とH3-MT-VAE：MiniMax H3の反復動画編集とVAE再構成"
genre: "article"
url: "https://make-profit.net/2026/12/12/genai-lab-184-mtvedit-h3-lovart-lora-for-multi-round-video-editing-on-minimax-h3-ref2va-360mb-keeps-quality-across-5-edits-h3-mt-vae-decoder-finetune-psnr-24-28-to-30-64-db-at-round-10-comfyui-format/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "記事著者自身が未検証と明記。ComfyUI変換版が元LoRAと同じ内容であることや、紹介された効果の独立再現は確認されていない。H3-MT-VAEの数値はLovart Researchの評価条件に基づく作者報告。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131548453109170454"]
fetched_at: "2026-12-27T14:00:03.543338+00:00"
---

# MTVEdit-H3とH3-MT-VAE：MiniMax H3の反復動画編集とVAE再構成

## テーマ

- MiniMax H3のref2vaで複数回編集する際の劣化を抑えるMTVEdit-H3 LoRAと、反復エンコード・デコード時の再構成品質を扱うH3-MT-VAEを紹介。ComfyUI向けLoRAの配置と設定、評価条件、制約をまとめている。

## 著者の主張

- 記事では、MTVEdit-H3をH3 ref2va向けの反復編集用LoRAとして説明し、ComfyUI版は層名を変換した複製で再学習なしと紹介している。H3-MT-VAEについては、200本の動画を10回往復させた作者評価で、10回目のPSNRが元VAEの24.28dBから30.64dBに改善したと記載。音声は1回目の指標が元VAEより低いとも述べている。

## 裏取り・注意点

- Stableyogiの配布ページには、ComfyUI/models/lorasへの配置、H3の参照から動画へのワークフローでモデル後段にLoRAローダーを追加し、強度1.0にする手順がある。配布者はComfyUI向け形式への変換で再学習していないと説明。Lovart ResearchのH3-VAE-MT READMEは、エンコーダを凍結してデコーダと入力射影を微調整する構成、200本平均の評価、MP4書き出し前に10回往復する条件を記載し、10回目のPSNR値も記事と一致する。これらは配布者・研究者の記述であり、独立した再現確認ではない。記事著者は自身の未検証を明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/12/genai-lab-184-mtvedit-h3-lovart-lora-for-multi-round-video-editing-on-minimax-h3-ref2va-360mb-keeps-quality-across-5-edits-h3-mt-vae-decoder-finetune-psnr-24-28-to-30-64-db-at-round-10-comfyui-format/
ComfyUI向け配布ページ: https://huggingface.co/Stableyogi/MTVEdit-H3-ComfyUI
Lovart ResearchのMTVEdit-H3: https://huggingface.co/lovartai/MTVEdit-H3
Lovart ResearchのH3-VAE-MT README: https://huggingface.co/lovartai/H3-VAE-MT/blob/main/README.md?code=true

## 変更履歴

- 2026-12-27: 初回登録
