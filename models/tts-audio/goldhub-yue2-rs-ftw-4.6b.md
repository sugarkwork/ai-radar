---
name: "YuE2-RS-FTW-4.6B"
genre: "tts-audio"
url: "https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B"
model: "goldhub/YuE2-RS-FTW-4.6B"
license: "cc-by-nc-sa-4.0"
flags: ["unverified"]
risk_notes: "音声品質の比較結果は作者の報告。ComfyUIでは作者が検証した版に38層対応パッチが必要で、未適用では一部の層が読み込まれないと報告されている。"
downloads: 104254
likes: 425
created: "2026-11-26"
updated: "2026-12-14"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/DidoofficialM/status/2134510588562731265"]
fetched_at: "2026-12-20T21:16:10Z"
---

# YuE2-RS-FTW-4.6B

## 出来ること

- 歌詞とスタイル指定から楽譜、音楽トークン、音響潜在表現を生成し、VAEで音声に変換する。作者の技術資料では最大8分の楽曲と48 kHzステレオ出力を説明している。

## 目的・背景

- YuE2-3Bを基に層を追加したモデル。作者によると28層から38層へ拡張し、RTX 3090三枚で学習した。追加層の初期化と学習については付属論文に記載されている。

## 収録ファイル

- BF16、Q8_0、Q6_KのGGUF、Transformers用safetensorsと設定、ComfyUI用チェックポイント、推論・統合手順、技術論文を収録。作者の記載ではQ6_Kは3.77 GB。

## 実行条件

- ローカル実行には対応エンジンとVAEが必要。作者はRuach Studio、CLI、ComfyUI向けの利用方法を案内している。重みのライセンスはCC BY-NC-SA 4.0。生成曲の商用利用については作者が個人向け許諾の条件を別途説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- CLIではINFERENCE.mdに従い、対応するGGUFとVAEを準備する。ComfyUIでは対応する深さ読み込みパッチの要否を確認し、付属チェックポイントをComfyUI/models/checkpoints/に配置する。Load Checkpointで読み込み、公式YuE2ワークフローの対応箇所に指定する。

## 変更履歴

- 2026-12-20: 初回登録
