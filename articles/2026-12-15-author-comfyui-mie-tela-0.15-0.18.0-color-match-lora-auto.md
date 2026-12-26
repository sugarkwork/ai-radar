---
name: "ComfyUI-Mie-Tela 0.15〜0.18.0：セグメント継続、潜在拡大、Color Match、LoRA Autoの解説"
genre: "article"
url: "https://make-profit.net/2026/12/14/genai-lab-195-comfyui-mie-tela-0-15-to-0-18-0-six-releases-dec-13-segment-sampler-audio-video-continuation-native-upscale-m-plus-n-h3-image-edit-color-match-h3-soft-lora-auto-fold-branch-preload-codec/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "記事のRTX 5080・RTX 3060の結果は著者がREADMEの実測として紹介した値で、独立実測ではない。確認できた公式READMEは現在の新しい版であり、対象記事が扱う0.15〜0.18.0当時の仕様・測定条件を版ごとに照合できていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132235886779838729"]
fetched_at: "2026-12-26T21:55:10.872643+00:00"
---

# ComfyUI-Mie-Tela 0.15〜0.18.0：セグメント継続、潜在拡大、Color Match、LoRA Autoの解説

## テーマ

- ComfyUI-Mie-Telaの0.15.0〜0.18.0で追加されたセグメント継続、潜在空間でのM+N拡大、H3 Image編集、Color Match／H3 Soft後処理、LoRA Auto、Preload Codecs、RAM Budgetをまとめた技術解説。

## 著者の主張

- 著者は、Tela Segment Samplerで前セグメントのAV潜在を次の入力へつなぎ、audio_video設定なら対応するTela版で映像と音声を一度の描画で継続できると説明している。M+N拡大は低解像度側でM stepを実行し、潜在を3D-Convアップスケーラで拡大した後、高解像度側でN stepを実行する手順。後処理はVAE Decode → Color Match → H3 Soft → Create Videoの順で、複数バッチは時系列順にまとめるよう案内している。LoRA Auto／Preload Codecs／RAM Budgetの比較値は記事がREADME由来として紹介する著者記載の測定であり、独立検証済みの性能値としては扱えない。

## 裏取り・注意点

- 公式GitHub READMEを確認。現在のREADMEにはColor Match and H3 Softの利用例、Preload CodecsとRAM Budgetの設定説明、LoRAのauto設定に関する記述がある。一方、取得したREADMEは対象記事の0.15〜0.18.0より新しい版の内容を含むため、過去版固有の仕様や記事中の測定値をそのまま検証する資料にはならない。記事自身も当方未検証と明記している。記事内の手順・数値は著者の説明または著者がREADME由来として報告した内容として参照すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文：https://make-profit.net/2026/12/14/genai-lab-195-comfyui-mie-tela-0-15-to-0-18-0-six-releases-dec-13-segment-sampler-audio-video-continuation-native-upscale-m-plus-n-h3-image-edit-color-match-h3-soft-lora-auto-fold-branch-preload-codec/
公式README：https://github.com/MieMieeeee/ComfyUI-Mie-Tela/blob/main/README.md

## 変更履歴

- 2026-12-26: 初回登録
