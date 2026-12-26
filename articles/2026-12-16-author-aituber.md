---
name: "フルデュプレックスなモデルでAITuber同士の掛け合い動画を作ってみよう"
genre: "article"
url: "https://developers.cyberagent.co.jp/blog/archives/68429/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事中の手順や作者の所感は独立に実行・検証していないため、実用性と再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ca_developers/status/2133054324179980557"]
fetched_at: "2026-12-26T04:51:48.236355+00:00"
---

# フルデュプレックスなモデルでAITuber同士の掛け合い動画を作ってみよう

## テーマ

- Full-duplexモデルを使ったAITuber同士の掛け合いデモを題材に、DualMind、J-Moshi、アバター連携、画像説明の会話への注入を試した作者本人の技術記事。

## 著者の主張

- 作者は、DualMindの起動例として `python -m moshi.conference --device-a cuda:0 --device-b cuda:1 --static conference_ui --port 8999` を掲載し、J-Moshiを2体つなぐ際は `moshi<=0.2.2` に固定してGPUごとにプロセスを分ける手順を紹介している。また、画像をVisionモデルで説明文に変換して最初のプロンプトに含め、画像切替時には説明文を会話へinjectする方法も記載。作者の試行ではinject時に会話が止まるような挙動があり、長時間対話では破綻しやすいと報告している。

## 裏取り・注意点

- 公式ブログに掲載された作者本人の手順・報告として確認。記事には実行コマンド、設定上の注意、デモ記録があるが、手順や作者の評価を独立に再現・検証したものではない。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CyberAgent Developers Blog「フルデュプレックスなモデルでAITuber同士の掛け合い動画を作ってみよう」 https://developers.cyberagent.co.jp/blog/archives/68429/

## 変更履歴

- 2026-12-26: 初回登録
