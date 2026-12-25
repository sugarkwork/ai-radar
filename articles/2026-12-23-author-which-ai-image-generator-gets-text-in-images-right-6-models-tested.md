---
name: "Which AI Image Generator Gets Text in Images Right? 6 Models Tested"
genre: "article"
url: "https://ideogram.ai/blog/best-ai-image-generators-for-text-in-images/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "比較はIdeogramによる自社テストで、各モデル・プロンプトにつき3画像。記事は小標本と明記しており、独立再現や他の文章・書体・言語での性能は確認されていない。結果は著者の報告として扱う。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ahab_developer/status/2136352922913079363"]
fetched_at: "2026-12-25T18:48:36.063356+00:00"
---

# Which AI Image Generator Gets Text in Images Right? 6 Models Tested

## テーマ

- 画像生成モデルが画像内の文字をどの程度正確に描画するかを、茶ラベル、英語・アラビア語・ヒンディー語のポスター、カフェの物体上の文字で比較する記事。

## 著者の主張

- 著者は6モデルに3種類のプロンプトを各3回実行し、全324行を画像の原寸で確認したと説明する。文字列の全ての文字・数字・アクセント・句読点が一致した場合に正確と採点。記事の集計ではIdeogram 4.6は54行中53行正確、全指定文字だけで構成された画像は9枚中8枚。著者の実用手順は、各行を引用符で囲み、行の内容と配置を指定し、余分な文字を禁止する指示を加え、複数案を生成して100%表示で校正すること。

## 裏取り・注意点

- 記事本文で確認できた比較条件は、全モデルをIdeogram API経由で同日実行、正方形・約2048×2048ピクセル、各プロンプト3画像、再実行なし。著者は自身のテスト結果として報告しており、第三者による再現や独立測定は確認していない。著者自身も3画像ずつの小標本として、印刷前に fluent reader による確認を勧めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ideogram公式ブログ記事「Which AI Image Generator Gets Text in Images? 6 Models Tested」。公開日と本文の比較条件・結果・手順を記事上で確認。

## 変更履歴

- 2026-12-25: 初回登録
