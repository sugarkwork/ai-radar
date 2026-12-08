---
name: "生成AI研究室(165) NVIDIAの4ステップ——AnyFlow 2.0のH3向けLoRAと、telaが4日でv0.4.2→v0.5.6"
genre: "video-gen"
url: "https://make-profit.net/2026/12/08/genai-lab-165-nvidia-anyflow-2-0-4-step-lora-minimax-h3-ref2va-t2va-33b-distributional-trajectory-regression-apache-2-0-vs-pi-h3-tela-v0-5-6-anyflow2-preset-rtx-4090-19-7s-to-45-4s-dec-2026/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "RTX 4090の生成時間・速度比較は記事およびtela READMEに掲載された報告値で、独立した実測結果ではありません。記事も著者自身の実測ではないと明記しています。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/Phantom_202601/status/2130036241420992767"]
fetched_at: "2026-12-08T02:41:50.596057+00:00"
---

# 生成AI研究室(165) NVIDIAの4ステップ——AnyFlow 2.0のH3向けLoRAと、telaが4日でv0.4.2→v0.5.6

## テーマ

- NVIDIA AnyFlow 2.0のMiniMax H3向け4ステップLoRA（Ref2VA/T2VA）と、推論エンジンtelaでの利用・更新内容を紹介する技術記事。

## 著者の主張

- 著者は、AnyFlow 2.0が軌道と分布の監督を同じ中間状態に適用するDTRを用いること、H3向けRef2VA/T2VAの4ステップLoRAとComfyUI向け実装があることを説明しています。また、telaでの設定例、自動適用される4ステップ・euler・CFG 1.0・shift 12/3、6/8ステップへの変更、量子化方法を紹介。RTX 4090の生成時間や比較速度は著者が独立実測した値ではなく、記事およびtela READMEに掲載された報告値です。

## 裏取り・注意点

- arXiv論文でDTRの説明と蒸留性能に関する論文上の主張を確認。配布ページではH3-Ref2VA-33B/H3-T2VA-33Bを含むLoRAコレクションとApache-2.0の記載を確認。tela公式READMEではAnyFlow 2.0のプリセット、設定、実行例、RTX 4090の掲載値を確認しました。性能値の独立再現性、記事記載の各条件での実機動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（2026-12-08）: https://make-profit.net/2026/12/08/genai-lab-165-nvidia-anyflow-2-0-4-step-lora-minimax-h3-ref2va-t2va-33b-distributional-trajectory-regression-apache-2-0-vs-pi-h3-tela-v0-5-6-anyflow2-preset-rtx-4090-19-7s-to-45-4s-dec-2026/
論文: https://arxiv.org/abs/2612.05524
LoRA配布ページ: https://huggingface.co/dc-ai/AnyFlow2-LoRA-Collections
tela公式README: https://github.com/sfumato-ai/tela

## 変更履歴

- 2026-12-08: 初回登録
