---
name: "生成AI研究室(131) ComfyUI H3 Video Upsampler——潜在アップスケーラとタイル再描画で完成動画を拡大する手順"
genre: "video-gen"
url: "https://make-profit.net/2026/11/27/genai-lab-131-comfyui-h3-video-upsampler-finished-minimax-h3-clip-to-1080p-latent-upscaler-open-h3-regenerate-2k-tiled-redraw-3-steps-redraw-start-0-6-ic-mode-ref2va-face-pass-file-to-file-low-memory/"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "記事の手順・設定は作者の記述とリポジトリREADMEで確認できるが、記事作者は自身の環境で未検証としており、こちらでも実機での動作・画質・処理時間・VRAMを確認していない。16GB環境での可否や効果の再現性は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Phantom_202601/status/2126049126811066750"]
fetched_at: "2026-12-31T12:10:56.211673+00:00"
---

# 生成AI研究室(131) ComfyUI H3 Video Upsampler——潜在アップスケーラとタイル再描画で完成動画を拡大する手順

## テーマ

- ComfyUI用のH3動画アップスケーラについて、潜在アップスケール後にタイル単位で再描画するregen2k方式と、元フレームを参照して再描画するic方式を説明する記事。ファイル入力から動画を書き出す長尺向けノードや、顔の再描画設定も扱う。

## 著者の主張

- 記事では、regen2kの目安として出力サイズmegapixels=2、redraw_steps=3、redraw_start=0.6を挙げ、redraw_start=0.8はより鋭くなる一方で顔が変わる可能性があると説明している。ic方式は元フレームを参照するため顔・文字・口を保ちやすいが、約1.7倍遅いという。ファイル→ファイルのノードは長尺でもメモリ使用量が低いとしている。これらは作者の説明・所感であり、記事作者自身は未検証と明記している。

## 裏取り・注意点

- 記事に記載されたComfyUI v0.38.0以上、regen2k/icの必要モデルと配置先、megapixels・redraw_steps・redraw_startの説明、ファイル入出力ノードは、作者の公式GitHub READMEでも確認できる。READMEはredraw_steps=2が作者の試行で同等に見えたこと、icが約1.7倍遅いこと、長尺向けノードのメモリ使用に関する説明も掲載する。実機での独立検証、画質比較値、処理時間・VRAMの測定値は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（2026-11-27公開）: https://make-profit.net/2026/11/27/genai-lab-131-comfyui-h3-video-upsampler-finished-minimax-h3-clip-to-1080p-latent-upscaler-open-h3-regenerate-2k-tiled-redraw-3-steps-redraw-start-0-6-ic-mode-ref2va-face-pass-file-to-file-low-memory/
作者の公式リポジトリREADME: https://github.com/sandpies/ComfyUI-H3-Video-Upsampler

## 変更履歴

- 2026-12-31: 初回登録
