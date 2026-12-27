---
name: "SVG Wave"
genre: "link-asset"
url: "https://github.com/anup-a/svgwave"
repo: "anup-a/svgwave"
license: "unknown"
stars: 727
language: "JavaScript"
created: "2020-10-05"
updated: "2026-10-25"
forks: 72
open_issues: 28
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 5408
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンス、生成物の商用利用条件、素材の再配布条件の記載を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:30:34.099825+00:00"
---

# SVG Wave

## 出来ること

- 波のレイヤー数、山谷数、色を調整し、グラデーションやアニメーションを付けられる。READMEにはSVGまたはPNGでの書き出しが記載されている。

## 目的・背景

- UIやWebサイトで使うグラデーションSVG波形を生成するツール。READMEでは「tiny, free and beautiful」と紹介されているが、ライセンスや生成物の利用条件は記載されていない。

## 依存関係

- READMEの記載では、Preact、Tailwind、Webpackを使用。CLI生成はCreatica CLIの`@creatica/cli`に含まれる`svgwave`ジェネレーターを使う。

## 実行条件

- Webアプリとして利用する方法のほか、Creatica CLIからの生成例がREADMEにある。CLI例は`npx @creatica/cli gen svgwave`を実行し、幅・高さ・色・背景・波形パラメーターを指定してSVGを書き出す。必要なNode.js等のバージョンはREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象：GitHubリポジトリのソフトウェアおよび関連ドキュメント。独自の「License」条項（版の明記なし）。条項はソフトウェアの利用を許可する一方、商用利用・改変・複製を禁止しています。（出典: https://github.com/anup-a/svgwave/blob/main/LICENSE）
商用利用: 対象：リポジトリのソフトウェア。商用利用は禁止。生成したSVG/PNGなどの作品への商用利用許可は、確認した配布元資料に明記がなく不明です。ソフトウェアの複製・再配布にも制限があり、著作権表示と許諾文の同梱が条件です。（出典: https://github.com/anup-a/svgwave/blob/main/LICENSE）
クレジット表記: 対象：ソフトウェアの複製または実質的な一部。著作権表示・許諾文の同梱が必要。生成作品へのクレジット掲載要否は確認資料に明記なし。（出典: https://github.com/anup-a/svgwave/blob/main/LICENSE）
対応ファイル形式: 対象：ジェネレーターの出力。READMEはSVGまたはPNGへの書き出しを明記。対応バージョンの明記なし。（出典: https://github.com/anup-a/svgwave）

## 最短手順

- CLIを使う場合のREADME掲載例：`npx @creatica/cli gen svgwave -w 1440 -h 500 -c "#F78DA7,#8ED1FC" --bg "#0000" --set numRows=3 --set numCols=5 --set shapeHeight=7.5 -o wave.svg`。Webアプリでは波形を調整し、Export SVGから書き出す。

## 変更履歴

- 2026-12-27: 初回登録
