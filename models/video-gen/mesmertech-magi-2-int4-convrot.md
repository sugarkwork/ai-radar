---
name: "MAGI-2 INT4 ConvRot"
genre: "video-gen"
url: "https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot"
flags: ["unverified"]
risk_notes: "投稿者が尋ねた256GB RAM環境での動作可否や必要な最小RAMは、確認した資料では特定できない。Hugging Faceのメタデータはライセンスをotherとする一方、モデルカードはMAGI Model Community Licenseを明示している。"
model: "mesmertech/MAGI-2-INT4-ConvRot"
downloads: 0
likes: 9
created: "2026-12-28"
updated: "2026-12-28"
license: "other"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/alfredplpl/status/2137674740827603200"]
fetched_at: "2026-12-29T07:28:37Z"
---

# MAGI-2 INT4 ConvRot

## 出来ること

- MAGI-2の非公式INT4量子化チェックポイント。対応するComfyUIラッパーを使い、テキストや画像を入力とする動画生成に利用できる。配布者はステレオ音声付き動画の生成例を公開している。量子化は非可逆で、画質に影響する可能性がある。

## 目的・背景

- Sand AIの482Bパラメータの音声・動画生成モデルをINT4 ConvRot形式に変換した配布物。モデルカードによると、商用利用にはSand AIの別途書面ライセンスが必要で、モデルや出力を他のAIモデルの開発・改善に使うことにも制限がある。再配布にはライセンス、NOTICE、帰属表示などの条件がある。

## 収録ファイル

- 量子化されたtransformerの41分割safetensors、インデックス、音声統計、復元用スクリプトなどを収録。transformerのディスク容量は244.85GB（228.04GiB）。テキストエンコーダーや音声・動画用VAEなどは別途必要。

## 実行条件

- 配布者が案内するComfyUI-MAGI2WrapperはNVIDIA Ampere以降のGPU、CUDA版PyTorch 2.8以降、最近のComfyUIを案内している。標準のComfyUIや元のMAGI-2ローダーは、このパック形式を直接サポートしない。配布者はRTX PRO 6000 Blackwell 96GBでの生成を報告しているが、256GB RAMでの動作は確認できない。WindowsではラッパーのCPU経路のみテスト済みとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードからリンクされたComfyUI-MAGI2Wrapperの導入手順に従い、ダウンローダーで `--format int4` を指定する。対応するINT4ワークフローを開き、MAGI-2 Load Modelで `MAGI-2-INT4-ConvRot` を選択する。必要な補助モデルとその利用条件は別途確認する。

## 変更履歴

- 2026-12-29: 初回登録
