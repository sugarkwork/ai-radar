---
name: "AURA: Audio-Driven Streaming Avatars in Real Time"
genre: "video-gen"
url: "https://kyutai.org/aura/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "速度・品質の数値は記事中でKyutaiが報告した評価結果。第三者による独立検証や、記事の手順を用いた実環境での再現性は確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124178527868375121"]
fetched_at: "2026-12-26T14:49:49.376639+00:00"
---

# AURA: Audio-Driven Streaming Avatars in Real Time

## テーマ

- AURAの音声駆動ストリーミングアバター生成方式と、推論時のチャンク処理・rolling KV cacheを解説するKyutaiの技術記事。

## 著者の主張

- 著者らは、50ステップの双方向モデルを4ステップの因果モデルへ蒸留し、音声チャンクごとに動画を生成すると説明している。rolling KV cacheでは最初のidentity anchorと直近のチャンクを保持し、長時間配信でもメモリ使用量を一定にする設計だという。記事掲載の単一H100での評価では、AURA 1.3Bは576p・20.7 FPS、AURA 5Bは720p・9.7 FPS。これらは記事の著者らによる報告値。

## 裏取り・注意点

- 公式記事本文で方式、評価対象・条件、公開日を確認。記事はコードと両モデルの重み、合成動画データセットの公開を述べている。投稿にある「重みは非商用利用」という条件は、この確認で開いた記事本文からは確認できなかったため、ここでは利用条件として断定しない。記事に記載された性能値の独立実測と実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kyutai公式記事「AURA: Audio-Driven Streaming Avatars in Real Time」 https://kyutai.org/aura/

## 変更履歴

- 2026-12-26: 初回登録
