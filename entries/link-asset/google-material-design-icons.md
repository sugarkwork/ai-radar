---
name: "Google Material Design Icons"
genre: "link-asset"
url: "https://github.com/google/material-design-icons"
repo: "google/material-design-icons"
license: "Apache-2.0"
stars: 54589
language: "unknown"
created: "2014-10-08"
updated: "2026-10-23"
forks: 9736
open_issues: 432
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 5170545
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:13:35.310416+00:00"
---

# Google Material Design Icons

## 出来ること

- GoogleのMaterial Symbols（現行セット）とMaterial Icons（クラシックセット）のアイコン素材を利用できます。READMEによると、SymbolsにはOutlined・Rounded・Sharpの可変フォントがあり、CSSなどで光学サイズ・ウェイト・グレード・塗りつぶしの軸を調整できます。IconsはOutlined・Filled・Rounded・Sharp・Two toneのスタイルを含みます。

## 目的・背景

- アイコンはMaterial Designのガイドラインに沿って設計されています。READMEではMaterial Symbolsを2022年4月に導入された現行セット、Material Iconsを更新停止済みのクラシックセットとして区別しています。

## 依存関係

- READMEに記載されたGoogle FontsのWebフォント利用手順では、外部ライブラリや実行環境の依存条件は示されていません。

## 実行条件

- READMEには、WebプロジェクトでGoogle Fontsのスタイルシートを読み込む例があります。ローカル利用では、リポジトリ内のfontまたはvariablefontフォルダーにある事前生成フォントをプロジェクトに含める方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Google Material Symbols / Material Icons のアイコン素材は Apache License, Version 2.0。README は両アイコンセットについてこのライセンスで製品に組み込めると記載。（出典: https://github.com/google/material-design-icons）
商用利用: Material Symbols / Material Icons を製品に組み込んで利用可能。改変・再共有も可能。アイコンを含む素材そのものの再配布には Apache 2.0 §4 の条件（ライセンスの複製提供、変更ファイルへの変更表示、該当する著作権等の表示保持など）が適用される。（出典: https://github.com/google/material-design-icons/blob/master/LICENSE）
クレジット表記: アプリの About 画面でのクレジット掲載は推奨だが不要。素材再配布時は Apache 2.0 §4 の該当する著作権・帰属表示を保持し、受領者にライセンスのコピーを提供する条件あり。（出典: https://github.com/google/material-design-icons）
対応ファイル形式: Material Icons 用リポジトリ内ディレクトリとして android、font、ios、png、src が明記。Material Symbols 用として symbols、variablefont が明記。README は Material Symbols が可変フォントであり、Outlined／Rounded／Sharp の3種類を記載。拡張子は該当箇所に明記なし。（出典: https://github.com/google/material-design-icons）

## 最短手順

- WebでMaterial Symbolsを使う例として、HTMLに`<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined" rel="stylesheet">`を追加します。Material Iconsの場合は`https://fonts.googleapis.com/css2?family=Material+Icons`を読み込みます。詳細はREADMEが案内するGoogle Fonts開発者ガイドを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
