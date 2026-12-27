---
name: "Introducing Familiar-1: Converting text LLMs to duplex models without compromising intelligence"
genre: "article"
url: "https://familiar.io/blog/introducing-familiar-1"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "ベンチマークと通話評価は記事に記載されたFamiliar側の結果で、独立再現は未確認。記事は評価条件と限界（ベンチマークごとの誤差幅、通話試験の条件など）も記載しているため、比較結果を一般的な優位性として断定しない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131615029686411546"]
fetched_at: "2026-12-27T12:02:24.177417+00:00"
---

# Introducing Familiar-1: Converting text LLMs to duplex models without compromising intelligence

## テーマ

- Familiar-1の全二重音声モデルの構成と、音声ベンチマーク・ライブ通話による評価。

## 著者の主張

- Familiarは、テキスト基盤モデルを全二重音声モデルに変換する手法を用いた27BモデルとしてFamiliar-1を紹介している。記事によると、モデルは80 ms単位で入力音声を聞きながら発話の開始・継続・譲りを判断し、単一のNVIDIA A100 80 GBで実時間より速く処理したという。4種の音声ベンチマーク平均はFamiliar-1が75.2%、比較対象のGPT-Liveが71.4%。ライブ通話での初語までの中央値は0.94秒対1.25秒、割り込み後に音声送信を止める中央値は0.48秒対1.28秒と報告している。これらは記事著者の測定結果である。

## 裏取り・注意点

- 記事はベンチマークの入力・採点方法、応答時間制限、概算誤差幅、およびライブ通話の比較条件を記載している。たとえばベンチマークは音声で質問・回答し、gpt-6.1-solで採点、BBAの誤差目安は±2ポイント、他の小規模セットは±5ポイントとしている。通話評価は同一マシン経由の試験で、割り込み評価には各システム30通話を用いたと説明。記事にある評価・性能値は独立再現されたものではない。公式ドキュメントではFamiliar-1は英語のみ、WebRTC専用で、セッションは5分で終了すると明記されている。

対応言語: 音声モデルの対応言語は英語のみ（Familiar公式ドキュメントの現行記載）。（出典: https://familiar.io/docs）
日本語対応: 日本語音声には非対応。公式ドキュメントはモデルが英語のみと明記している。（出典: https://familiar.io/docs）

## 出典

- [Familiar公式ブログ: Introducing Familiar-1](https://familiar.io/blog/introducing-familiar-1)
[公式ドキュメント](https://familiar.io/docs)

## 変更履歴

- 2026-12-27: 初回登録
