---
name: "文字起こしAI「Haas-ja-v1.0」とは——使い方と弱点"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-11-03-haas-ja-v1-japanese-asr-kaimom-pro.html"
published: "2026-11-03"
flags: ["unverified"]
risk_notes: "記事中のKurage AI MOM Pro（Haas版）の価格・提供予定は記事著者側の計画であり、Haas-ja-v1.0自体の仕様ではない。性能値は開発元の公開ベンチマークで、H200・所定のバッチサイズ等に依存する。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/xb_bittensor/status/2124829207809437750"]
fetched_at: "2026-12-04T11:17:22.126097+00:00"
---

# 文字起こしAI「Haas-ja-v1.0」とは——使い方と弱点

## テーマ

- Third Intelligenceの日本語音声認識モデルHaas-ja-v1.0の概要、導入手順、長時間音声の処理、固有名詞向けカスタム語彙、性能評価と制約を解説する記事。

## 著者の主張

- 著者は、Haas-ja-v1.0を日本語の文字起こしに適したモデルとして紹介し、固有名詞の表記を語彙登録で補正できることや、長時間音声用の処理方法を説明している。記事記載の精度・速度の比較値は開発元の公表値であり、著者の環境での測定ではない。記事著者はNVIDIA GPU搭載サーバー向け製品への組み込みを計画している。

## 裏取り・注意点

- モデル提供元のモデルカードでは、日本語音声認識モデルであり、Linux、NVIDIA GPU、Python 3.11以降、NeMo 2.7が要件とされる。短い音声・長時間音声の推論例、固有名詞の読みと表記を登録する方法、話者分離との組み合わせが掲載されている。提供元は5つの公開データセット、計23.38時間の評価でCER strict 6.12%を報告し、評価対象の公開モデル中で最良と説明する一方、速度比較はH200と所定のバッチサイズでの測定でハードウェア等に依存すると明記している。モデル単体は誰が話したかを認識せず、低遅延ストリーミングや出力表記の制御にも限界がある。記事の日本語対応説明はモデルカードの日本語音声認識という記載と一致する。

対応言語: 日本語の音声認識に対応。モデルカードはJapanese speech recognition modelと説明し、日本語ベンチマークで評価している。（出典: https://huggingface.co/third-intelligence/Haas-ja-v1.0）
日本語対応: 日本語音声の認識に対応。公式モデルカードでは日本語音声認識モデルと明記。（出典: https://huggingface.co/third-intelligence/Haas-ja-v1.0）

## 出典

- 記事本文・公開日: https://exbridge.jp/vibeblog/2026-11-03-haas-ja-v1-japanese-asr-kaimom-pro.html
モデル提供元の公式モデルカード: https://huggingface.co/third-intelligence/Haas-ja-v1.0

## 変更履歴

- 2026-12-04: 初回登録
