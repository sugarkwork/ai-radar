---
name: "CSSgram"
genre: "link-asset"
url: "https://github.com/una/CSSgram"
repo: "una/CSSgram"
license: "MIT"
stars: 5381
language: "HTML"
created: "2015-09-26"
updated: "2021-08-01"
forks: 393
open_issues: 55
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 60645
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/awe0_io/status/2138564727970385964"]
fetched_at: "2026-12-31T19:14:41.191869+00:00"
---

# CSSgram

## 出来ること

- CSS FiltersとCSS Blend Modesを利用し、画像にInstagram風のフィルター効果を適用する。READMEでは25種類のフィルター名を掲載。HTMLでは画像を`<figure>`などのコンテナで囲み、そのコンテナにフィルター名のクラスを付ける方法、またはSassの`@extend`/`@include`で適用する方法が案内されている。

## 目的・背景

- CSSによる色調・グラデーションの重ね合わせなどでフィルター効果を表現し、Web上で画像を編集する用途を想定している。READMEは、疑似要素を使うためフィルターを`<img>`のような置換要素へ直接適用せず、包含要素に適用するよう説明している。

## 依存関係

- CSSクラス利用ではCSSgramのスタイルシートをCDNから読み込むか、CSSファイルを取得してプロジェクトにリンクする。Sass利用では`source/scss/`内のファイルをプロジェクトに含める。READMEはフィルター実装にCSS FiltersとCSS Blend Modesを使用すると説明している。

## 実行条件

- Webページ上で利用するCSS/Sassライブラリ。README記載のブラウザー対応はChrome 43以降、Firefox 38以降、Edge 13、Opera 32以降、Safari 8以降で、Internet Explorerは非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: CSSgramのコードおよび付属ドキュメントにはMIT License (MIT) が記載されています。（出典: https://github.com/una/CSSgram/blob/master/LICENSE）
商用利用: CSSgramのコードは商用作品での利用およびコードの複製・改変・配布・販売が許可されています。コードのコピーまたは実質的な部分を配布する場合は、著作権表示と許諾表示を含める条件があります。これはリポジトリ内コードの条件であり、第三者の写真等には適用を推測できません。（出典: https://github.com/una/CSSgram/blob/master/LICENSE）
クレジット表記: クレジット掲載は別途必須とは記載されていません。コードのコピーまたは実質的な部分に、著作権表示と許諾表示を含める必要があります。指定表示は「Copyright (c) 2015 Una Kravets」とMIT Licenseの許諾文です。（出典: https://github.com/una/CSSgram/blob/master/LICENSE）
対応ファイル形式: CSSgramのコード配布形式としてCSS（.css）とSass/SCSS（.scss）がREADMEに記載されています。READMEにはバージョン対応の明記は確認できません。（出典: https://github.com/una/CSSgram）

## 最短手順

- CSSクラス方式: README記載のCDNまたはローカルCSSを読み込み、画像を`<figure class="aden">`のような包含要素に入れる。Sass方式: `cssgram.scss`を読み込み、包含要素のスタイルで`@extend %aden`または`@include aden()`を使う。

## 変更履歴

- 2026-12-31: 初回登録
