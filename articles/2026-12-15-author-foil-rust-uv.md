---
name: "Foil：Rust製の自動UV展開ツール紹介"
genre: "article"
url: "https://3dnchu.com/archives/foil/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "unverified。記事および公式READMEに記載された機能・比較値は、実機での動作や独立した再現性を確認していません。xatlasとの比較は開発元による12メッシュのベンチマークとして紹介されています。"
type: "article"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/ymt3d/status/2132815323904839757"]
fetched_at: "2026-12-17T02:34:34.462187+00:00"
---

# Foil：Rust製の自動UV展開ツール紹介

## テーマ

- Foilを使った3Dメッシュの自動UV展開と、記事で紹介されている仕組み・比較情報。

## 著者の主張

- 記事は、Foilが三角形メッシュのシーム選び、UV展開、単一の正方形アトラスへのパッキングを自動化し、Rust製のライブラリ・CLI・WebAssemblyモジュールとして利用できると紹介しています。シーム選択、SLIMによる展開、歪みや重なりがあるアイランドの再分割、アイランドのパッキングについて説明しています。記事が紹介するxatlasとの比較値（12メッシュ、平均処理時間Foil 255.0ms／xatlas 533.7ms、アトラス使用率Foil 59.9%／xatlas 55.4%）は開発元による結果です。

## 裏取り・注意点

- Foil公式READMEでは、CLIのビルドとOBJ入出力の例、Wasmのビルド・実行例、設定項目、MITライセンスが記載されています。公式READMEの12メッシュ比較では平均処理時間がFoil 255.0ms、xatlas 533.7ms、アトラス使用率がFoil 59.9%、xatlas 55.4%と記事の値に一致します。同READMEでは、歪みはxatlasの方がやや小さく、シームの折れ目配置率もxatlasが高いとされています。これらは開発元資料の記載であり、独立実測ではありません。実際の利用環境での動作・品質・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日：[3dnchu.comの記事](https://3dnchu.com/archives/foil/)。製品機能・手順・ライセンス・開発元ベンチマーク：[Foil公式リポジトリREADME](https://github.com/codepawl/foil)。

## 変更履歴

- 2026-12-17: 初回登録
