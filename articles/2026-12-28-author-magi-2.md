---
name: "MAGI-2の公開ウェイト、商用ライセンスと実行要件"
genre: "article"
url: "https://insight.tmcnet.com/insight/magi-2-video-model-opens-its-weights-but-limits-commercial-use-575f95"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "記事中のHiggsfieldの順位・投票数などの評価情報は提供元による報告であり、独立した性能評価としては確認していない。商用利用には別途書面契約が必要と公式モデルカードに記載されている。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rtehrani/status/2137688835442024937"]
fetched_at: "2026-12-29T00:06:17.802863+00:00"
---

# MAGI-2の公開ウェイト、商用ライセンスと実行要件

## テーマ

- Sand AIの動画・音声生成モデルMAGI-2について、公開ウェイトの利用条件とローカル推論に必要な計算資源を解説する記事。

## 著者の主張

- 記事は、MAGI-2が総482B・トークンあたり約27Bのパラメータを有し、テキスト、先頭画像、画像・動画・音声の参照から映像と音声を生成すると説明する。また、非商用利用は条件付きで認められる一方、営利組織の内部評価を含む商用利用にはSand AIとの別契約が必要で、公開構成では8基の約240GB GPUを要すると述べる。

## 裏取り・注意点

- Sand AIの公式モデルカードでは、482B総パラメータ・約27Bアクティブ、540p/720p、12.5/25fps、ステレオ44.1kHz、テキスト・画像・参照入力の各生成モードを確認できる。公式記載の推論構成は8 GPUで各約240GB、BF16のTransformer重みは約965GB。利用条件はMAGI Model Community License Agreement v1.0で、非商用利用は認められるが、営利組織の内部評価を含む商用利用には別の書面ライセンスが必要。MAGI-2や出力を別のAIモデルの訓練等に使う場合も書面許可が必要とされる。これらは公式資料の記述であり、実機での動作や生成品質を独立に検証した結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://insight.tmcnet.com/insight/magi-2-video-model-opens-its-weights-but-limits-commercial-use-575f95
Sand AI公式モデルカード: https://huggingface.co/sand-ai/MAGI-2
Sand AI公式推論コードREADME: https://github.com/SandAI-org/MAGI-2

## 変更履歴

- 2026-12-29: 初回登録
