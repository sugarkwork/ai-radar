---
name: "FlashCUA: Turning Open-Source VLMs into Real-Time Computer-Use"
genre: "article"
url: "https://cmu-l3.github.io/blog/2026/flashcua/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "性能値は記事の著者による報告で、独立測定として確認したものではない。記事ではAim TrainerのDeepSeek結果を225 ms/ターゲットとする一方、公式READMEの現行表は352 msとしており、値が食い違う。記事はDeepSeekの座標ずれ修正に触れるが、READMEにもモデルのクリック位置ずれに関する注意がある。記事中の各結果・現行実装との差は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2136824607286161509"]
fetched_at: "2026-12-27T01:03:36.537733+00:00"
---

# FlashCUA: Turning Open-Source VLMs into Real-Time Computer-Use

## テーマ

- オープンウェイトの視覚言語モデルを使ったリアルタイムGUI操作システムFlashCUAの設計と評価を解説する記事。

## 著者の主張

- 著者は、単一B300上のQwen4-35B-A3Bで約100 msのターン遅延を達成したと報告する。記事では、NVFP4、megakernel、speculative decoding、短いRIL操作表現、QUICによる永続接続と画面差分転送、処理段階のパイプライン化、生成中の操作実行、先行コンテキスト圧縮、行動プロンプトを説明している。性能と精度の数値は記事の著者による報告。著者は、未訓練モデルをそのまま本番投入することを勧めていない。

## 裏取り・注意点

- 公式記事には設計手順と評価の説明があり、記事自体をナレッジ記事として扱える。公式GitHub READMEにもQuickstart、必要環境、構成の説明がある。READMEによれば、GPUなしでスクリプト応答を使う経路はLinux x86-64、Python 3.12等が必要で、ライブ実行のQwen4経路にはB300アクセスと別途用意するモデルファイルが必要。macOSクライアント手順も案内されている。READMEのAim Trainer表ではDeepSeekは352 ms/ターゲットで、記事の225 msと異なるため、記事掲載値を独立確認済みとは扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://cmu-l3.github.io/blog/2026/flashcua/
公式README: https://github.com/Pranjal2041/flashcua

## 変更履歴

- 2026-12-27: 初回登録
