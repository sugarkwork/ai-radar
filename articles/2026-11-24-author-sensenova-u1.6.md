---
name: "SenseNova U1.6の公開と画像自己修正機能"
genre: "article"
url: "https://www.sensetime.com/en/news/sensenova-u1-6-open-source-20261126-1454"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "自己修正の学習は主にインフォグラフィックを対象としており、他の画像生成場面での効果は保証されていない。約10%の美的品質向上とUltraTextBenchの86.04から92.28への変化は、公式記事がSenseNova U1.6 Liteについて報告した社内評価であり、オープンウェイト版8Bの独立実測ではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/KOF97AI/status/2126479430948458896"]
fetched_at: "2027-01-02T07:53:33.915858+00:00"
---

# SenseNova U1.6の公開と画像自己修正機能

## テーマ

- SenseTimeによるSenseNova U1.6の公開告知。8Bオープンソースモデルの画像生成と、生成画像を元のプロンプトと照合して修正する自己修正機能を紹介する。

## 著者の主張

- SenseTimeは、自己修正を有効にすると初稿のインフォグラフィックをユーザーの元のプロンプトと照合し、文字のぼけ、誤字、文字化け、英語の綴り、番号の誤りなどを確認したうえで、元のプロンプトと初稿を文脈として改訂画像を生成すると説明している。自己修正の学習はインフォグラフィックに重点を置くとも記載している。SenseNova U1.6 Liteについて、社内評価でU1.5 Lite比の美的品質が約10%向上し、UltraTextBenchの高密度インフォグラフィック課題では自己修正有効時に86.04から92.28へ上がったと報告している。これらは提供元による評価結果である。

## 裏取り・注意点

- 公式記事には、生成した初稿を元のプロンプトと照合し、問題点を確認して修正版を生成する自己修正の説明がある。また、ComfyUI対応と公式GitHubへの案内が記載されている。自己修正の学習対象はインフォグラフィックに重点があり、他の画像生成場面にも機能が現れる場合があるという説明にとどまる。記事中の評価値はU1.6 Liteに関するSenseTimeの社内評価であり、8Bオープンウェイト版の独立評価として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SenseTime公式ニュース https://www.sensetime.com/en/news/sensenova-u1-6-open-source-20261126-1454
公式GitHubリポジトリ（記事内で案内） https://github.com/OpenSenseNova/SenseNova-U1
公式ComfyUIチュートリアル（記事内で案内） https://docs.comfy.org/tutorials/image/sensenova/sensenova-u1-6

## 変更履歴

- 2027-01-02: 初回登録
