---
name: "tela の --preview・OpenAI互換serve・量子化v2とComfyUI-Mie-Tela 0.19.2/0.19.3"
genre: "article"
url: "https://make-profit.net/2026/12/16/genai-lab-210-tela-master-dec-15-15-commits-after-v0-5-21-native-taeh3-live-preview-9-9mb-int8-unified-preview-flag-openai-images-videos-api-compliance-quant-v2-av-hessian-smoothquant-nvfp4-schur-repl/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事の著者は当方未実測と明記している。記事にある細部の機能説明や自己監査の結果は記事および作者側の記述として扱い、独立した動作確認とは区別する。公式READMEは対象機能の概要を裏付けるが、記事中の全仕様を個別には確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132951197112045949"]
fetched_at: "2026-12-26T07:34:07.901481+00:00"
---

# tela の --preview・OpenAI互換serve・量子化v2とComfyUI-Mie-Tela 0.19.2/0.19.3

## テーマ

- telaの2026年12月15日前後の変更として、統合された`--preview`指定、OpenAI互換HTTPサーバー、映像・音声を分けた量子化v2、監査・CUDA修正を紹介し、ComfyUI-Mie-Tela 0.19.2/0.19.3のローカル実行ファイル選択も扱う。

## 著者の主張

- 著者によると、`--preview <auto|on|off|linear|vae|path>[:fps=<N>]`でプレビュー方式を指定し、Kitty画像プロトコル対応端末では生成途中の画像を表示できる。量子化v2では映像・音声別のHessian採取や`--keep-int8-blocks <csv>`によるINT8保持ブロック指定などを追加したという。`tela serve`についてはOpenAI Images/Videos APIとの互換性を高めたと説明し、記事内にcurlで画像生成を呼ぶ例、動画ジョブを送って`/content`から取得する例、`--api-key`の記載がある。Mie-Tela 0.19.2/0.19.3ではローカルのtela実行ファイルを選択・保持できると述べる。これらの詳細および監査53件の修正完了は著者の説明。

## 裏取り・注意点

- 記事は具体的なオプション、探索順、API経路、量子化設定を記載する手順・技術情報源。公式tela READMEはC++20/CUDAの推論エンジン、OpenAI互換HTTPサーバー、Kittyプレビューを掲げる一方、ベータで安定版ではない旨も明記している。記事著者は未実測としているため、記事に記載された動作や細部の仕様を独立検証済みとは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日、CLI設定、API例、量子化とMie-Telaの変更説明）：https://make-profit.net/2026/12/16/genai-lab-210-tela-master-dec-15-15-commits-after-v0-5-21-native-taeh3-live-preview-9-9mb-int8-unified-preview-flag-openai-images-videos-api-compliance-quant-v2-av-hessian-smoothquant-nvfp4-schur-repl/
公式tela README（機能概要、対応GPU・導入条件、ベータ表記）：https://github.com/sfumato-ai/tela

## 変更履歴

- 2026-12-26: 初回登録
