---
name: "ACE Music V1 Flash：ループ型Transformerによるローカル歌入り音楽生成の解説"
genre: "tts-audio"
url: "https://make-profit.net/2026/12/14/genai-lab-198-ace-music-v1-flash-dec-11-looped-transformer-qwen3-5-2b-24-layers-as-32-whole-song-10-min-48khz-stereo-30-languages-first-audio-4-4s-rtx-5090-8gb-gpu-int4-mac-mlx-comfyui-support-18379-w/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "速度・ベンチマーク値は作者公表値で、記事執筆者による実機検証はありません。記事はComfyUIの対応を12/11のmaster上と記述していますが、公式リリース履歴ではv0.49.0に対応が記載されています。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132241283888619749"]
fetched_at: "2026-12-26T21:50:36.157114+00:00"
---

# ACE Music V1 Flash：ループ型Transformerによるローカル歌入り音楽生成の解説

## テーマ

- ACE Music V1 Flashのループ型Transformer構成、ローカルでの歌入り楽曲生成、ComfyUI対応、利用条件を紹介する技術解説。

## 著者の主張

- 記事は、Qwen3.5 2Bの24層を中央ブロックの反復で32層相当にする構成、説明文と任意の歌詞から最大10分・48kHzステレオの楽曲を生成する機能、ABC記譜による制御、複数の量子化構成を説明しています。5090で初音まで4.4秒、3分40秒の曲を55秒という値やベンチマーク順位は作者公表値として紹介されています。記事執筆者は当方未検証と明記しています。

## 裏取り・注意点

- ACE Music公式READMEは、最大10分・48kHzステレオ、30言語または器楽、RTX 5090で初音まで4.4秒、3分40秒の曲を55秒と記載し、速度・評価を作者側の測定として掲載しています。READMEには日本語版へのリンクもありますが、これはREADMEの翻訳であり、生成機能の日本語対応根拠とは区別してください。ComfyUI公式リリース履歴ではACE Music V1 Flash対応がv0.49.0に含まれると確認できます。性能の独立再測定はしていません。

対応言語: 公式READMEの主張では、説明文と任意の歌詞による歌唱生成は30言語に対応。READMEで日本語版も確認できるが、それ自体は生成言語の対応を示す根拠ではない。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/README.md）
日本語対応: 公式READMEは生成機能について30言語対応と記載するが、確認した箇所に言語名の一覧はなく、日本語を明示していないため個別の対応可否は不明。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/README.md）

## 出典

- 記事: https://make-profit.net/2026/12/14/genai-lab-198-ace-music-v1-flash-dec-11-looped-transformer-qwen3-5-2b-24-layers-as-32-whole-song-10-min-48khz-stereo-30-languages-first-audio-4-4s-rtx-5090-8gb-gpu-int4-mac-mlx-comfyui-support-18379-w/
ACE Music公式README: https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/README.md
ComfyUI公式リリース履歴: https://github.com/Comfy-Org/ComfyUI/releases

## 変更履歴

- 2026-12-26: 初回登録
