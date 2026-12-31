---
name: "H3 Re-Time v1——MiniMax H3の動画をフレーム単位で描き直すComfyUIノードの解説"
genre: "article"
url: "https://make-profit.net/2026/11/27/genai-lab-130-h3-re-time-v1-comfyui-per-frame-latent-1-to-1-instead-of-4-frames-rolling-window-restoration-rank16-lora-305mb-image-vae-temporal-stabilizer-optical-flow-fix-edges-hands-faces-nov-26-202/"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "記事執筆者は未検証と明記。画質改善の程度、処理時間、VRAM使用量の独立した実測は確認できない。専用LoRAのライセンスはHugging Face上で「other」とされ、利用条件の詳細は不明。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Phantom_202601/status/2126045177391558960"]
fetched_at: "2026-12-31T12:00:20.539012+00:00"
---

# H3 Re-Time v1——MiniMax H3の動画をフレーム単位で描き直すComfyUIノードの解説

## テーマ

- MiniMax H3の動画を各フレーム1潜在として符号化し、重なりのある窓で再処理するComfyUIカスタムノードと専用LoRAの構成・利用手順を紹介する記事。

## 著者の主張

- 記事は、H3 Re-TimeがImage VAEによる1フレーム1潜在の符号化、RoPEの等間隔化、重複する窓の自己回帰処理を行い、輪郭・手指・顔などの後処理候補になると説明。Temporal Stabilizerについても、DISオプティカルフロー等で時間的な揺らぎを抑える機能を紹介している。これらの画質上の効果は記事および作者の説明であり、独立実測の結果ではない。

## 裏取り・注意点

- 記事執筆者は未検証と明記。作者のGitHub READMEで、ComfyUI/custom_nodesへの配置、LoRAの配置とstrength 1.0、サンプルワークフロー、ノードの推奨配線、窓の既定値（commit 4、前後context 2、buffer 0）、batch_size=0の自動バッチ設定を確認できる。READMEは8〜32GB GPUへの対応を作者の説明として記載するが、独立した動作確認や性能測定は確認できない。記事・READMEとも画質改善量、処理時間、VRAMの実測値は示していない。LoRAのライセンス詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と作者の公式資料を参照。記事自体がノードの配線と設定をまとめた解説資料であり、記載手順を記事の内容として採録。

## 変更履歴

- 2026-12-31: 初回登録
