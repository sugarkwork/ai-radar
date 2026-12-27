---
name: "生成AI研究室(118) pi-H3——MiniMax H3を2〜4stepに蒸留し、最後のstepでVAEデコーダを通さず画素を直接出す"
genre: "video-gen"
url: "https://make-profit.net/2026/11/23/genai-lab-118-pi-h3-minimax-h3-in-2-to-4-steps-without-vae-decoder-dwd-stanford-luma-ai-nov-21-2026-comfyui-piflow-spark-h3-recommended-unlocked-rtx-3090-1344x768-5s-34-6s-adapters-h3-community-licens/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "記事は2026-11-23公開時点の情報を含み、現在の公式ComfyUI-piFlow資料はpi-H3 1.5のワークフローと手順を案内している。記事中の旧ワークフロー名やSpark-H3導入時の回避手順が現行版にも当てはまるかは未確認。作者ベンチと記事の要約値は独立実測ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2124650287839453273"]
fetched_at: "2026-12-27T06:19:44.278193+00:00"
---

# 生成AI研究室(118) pi-H3——MiniMax H3を2〜4stepに蒸留し、最後のstepでVAEデコーダを通さず画素を直接出す

## テーマ

- MiniMax H3向けpi-H3の少ステップ生成と、最後のステップでVAEデコーダを省くDWDを紹介。記事にはComfyUIでのワークフロー選択、必要モデルと配置先、疎注意の選択肢、旧環境での導入上の注意がまとめられている。

## 著者の主張

- 記事は、pi-H3が2または4ステップで動画を生成でき、DWDでは最終ステップで画素を直接予測すると説明する。記事掲載のRTX 3090ベンチでは、2-step DWD・INT8で1344×768の5秒動画が34.6秒。いずれも記事が引用・整理した作者側の説明や計測値で、独立実測ではない。

## 裏取り・注意点

- 公式ComfyUI-piFlowのpi-H3資料にも、2/4-stepアダプター、DWDワークフロー、GPUに応じたワークフロー選択と導入手順が記載されている。現行資料はpi-H3 1.5を対象としており、記事公開時の版と異なるため、旧ファイル名やSpark-H3の回避手順は現行環境で再確認が必要。記事筆者も未検証と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日：[make-profit.net](https://make-profit.net/2026/11/23/genai-lab-118-pi-h3-minimax-h3-in-2-to-4-steps-without-vae-decoder-dwd-stanford-luma-ai-nov-21-2026-comfyui-piflow-spark-h3-recommended-unlocked-rtx-3090-1344x768-5s-34-6s-adapters-h3-community-licens/)。公式ComfyUI手順：[Lakonik/ComfyUI-piFlow docs/piH3.md](https://github.com/Lakonik/ComfyUI-piFlow/blob/main/docs/piH3.md)。

## 変更履歴

- 2026-12-27: 初回登録
