---
name: "Any Model Suggestion for making seamless-loop gif"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yq5y2b/any_model_suggestion_for_making_seamlessloop_gif/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "5070 12GB・16GB RAMでの実用性や、Q4_K_M/Q5_K_M GGUF構成の適合性は独立に確認されていない。Wan公式READMEはFLF2Vと480P・81フレーム等を説明しているが、このコメントの具体的なComfyUI/GGUF構成や、同一画像を両端に指定した際のシームレス性を保証してはいない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2135376459426599288"]
fetched_at: "2026-12-22T20:16:18.344572+00:00"
---

# Any Model Suggestion for making seamless-loop gif

## テーマ

- 静止画から短いシームレスループ動画を作る方法についての質問投稿とコメント。

## 著者の主張

- コメント投稿者は、Wan 2.1 FLF2VをComfyUIで使い、同じ静止画を始点と終点に入力し、呼吸・漂う粒子・揺れる布など周期的な動きを指示する方法を提案している。また、480p・49〜81フレーム・16fpsで生成し、書き出し時に最後の重複フレームを除く手順を挙げている。これはコメント投稿者の助言であり、投稿者本人による実行報告や独立検証ではない。

## 裏取り・注意点

- Wan公式READMEでFirst-Last-Frame-to-Video機能を確認できる。READMEにはFLF2Vのモデルと実行例がある一方、コメントにある特定の量子化GGUF構成、5070 12GBでの適合性、同一画像を両端に指定したループ結果は確認できない。したがって、具体的な手順はコメント投稿者の提案として紹介し、実用性・再現性未確認とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿およびコメント: https://www.reddit.com/r/StableDiffusion/comments/1yq5y2b/any_model_suggestion_for_making_seamlessloop_gif/
Wan公式README: https://github.com/Wan-Video/Wan2.1/blob/main/README.md

## 変更履歴

- 2026-12-22: 初回登録
