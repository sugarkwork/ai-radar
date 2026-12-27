---
name: "Qwen4で賢くなった判断AI「Clef 2」。Jev互換・無償のまま精度急伸"
genre: "article"
url: "https://pc.watch.impress.co.jp/docs/news/2164299.html"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "Workers AIのAPIは入力100万トークンあたり0.24ドルで、出力トークンは無料。記事の「出力無料」はサービス全体が無料という意味ではない。ベンチマーク値はCloudflare公表値で、個別業務での精度や効果を保証するものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tetumemo/status/2131890599032975371"]
fetched_at: "2026-12-27T06:55:09.913793+00:00"
---

# Qwen4で賢くなった判断AI「Clef 2」。Jev互換・無償のまま精度急伸

## テーマ

- Cloudflareの意思決定モデルClef 2の機能、利用方法、ベンチマークを紹介する記事。

## 著者の主張

- 記事は、Qwen4を土台とすることで初代Clefから性能が伸び、文章を生成せず選択肢ごとの確率を返すため、分類や振り分けなどの判断処理に向くと説明している。

## 裏取り・注意点

- Cloudflare公式発表では、Clef 2はテキスト・JSON・画像を入力でき、1リクエスト最大32画像、質問は最大64件。Workers AIでは入力100万トークンあたり0.24ドル、出力トークンは無料。公式発表掲載のMMLU-Proは91.0（初代66.0）、ToolRetは65.3（初代69.1）で、指標によって結果は異なる。公式発表の測定値であり、読者の業務データでの性能は未確認。オープンウェイトはApache 2.0で公開されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日はPC Watch掲載情報で確認。仕様・料金・ベンチマークは[Cloudflare公式発表](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/)、モデルの公開とライセンスは[Cloudflare公式Hugging Faceモデルカード](https://huggingface.co/Cloudflare/clef-2)で確認。

## 変更履歴

- 2026-12-27: 初回登録
