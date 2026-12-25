---
name: "生成AI研究室(215): tela v0.5.23のSpectral TracingとMiniMax-H3-Singularity INT4/NVFP4"
genre: "video-gen"
url: "https://make-profit.net/2026/12/17/genai-lab-215-tela-v0-5-22-v0-5-23-dec-16-spectral-tracing-coarse-to-fine-dct-diffusion-0-65x-latent-start-no-extra-weights-plus-8-5mib-rtx-4090-int8-pika-lcm-6-step-dit-1-30x-total-1-23x-sfumato-mini/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事の速度・VRAM値は作者計測で、独立再測定は確認できない。画質への影響を示すSSIM等の数値も記事にないため、性能と画質の再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2133314411821736056"]
fetched_at: "2026-12-25T17:34:32.651386+00:00"
---

# 生成AI研究室(215): tela v0.5.23のSpectral TracingとMiniMax-H3-Singularity INT4/NVFP4

## テーマ

- tela v0.5.23のSpectral Tracingについて、粗い潜在解像度からDCT周波数空間を使って全解像度へ移行する仕組み、設定方法、利用制限をまとめた技術解説。MiniMax-H3-Singularityの量子化モデル情報や、同時期のtela変更点も扱う。

## 著者の主張

- 記事によると、Spectral Tracingは序盤のステップを潜在幅・高さ0.65倍で実行し、2D DCT周波数空間で全解像度に戻す。追加の重みや較正ファイルは不要で、記事記載の作者計測ではRTX 4090、INT8、Pika lcm 6step、73フレームの4場面平均でDiT処理が21.47秒から16.68秒（1.30倍）、全体が26.42秒から21.59秒（1.23倍）、VRAM増加が平均8.5MiB。`--spectral`またはHTTPの`spectral`指定が紹介され、記事は複数の併用不可オプションも列挙している。Singularity v1.3についてはW4A8 INT4 11.77GB、NVFP4 12.83GBと記載。これらの測定値・モデル情報は記事の記述として扱う。

## 裏取り・注意点

- tela公式READMEでも、Spectral Tracingの`--spectral on`、0.65倍の粗いステップ、DCTによる全解像度への復帰、追加重み・較正ファイル不要という説明を確認できる。記事の平均速度・VRAM値は記事中で作者計測と明記され、独立再測定は確認できない。記事自身もSSIM等の画質指標はREADMEにないとしている。Singularityのモデルカードは配布物の別資料であり、本掲載対象は記事。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/17/genai-lab-215-tela-v0-5-22-v0-5-23-dec-16-spectral-tracing-coarse-to-fine-dct-diffusion-0-65x-latent-start-no-extra-weights-plus-8-5mib-rtx-4090-int8-pika-lcm-6-step-dit-1-30x-total-1-23x-sfumato-mini/
tela公式README: https://github.com/sfumato-ai/tela/blob/main/README.md
v0.5.23公式リリース: https://github.com/sfumato-ai/tela/releases/tag/v0.5.23
Singularityモデルカード（記事内で扱う別配布物）: https://huggingface.co/sfumato-ai/MiniMax-H3-Singularity

## 変更履歴

- 2026-12-25: 初回登録
