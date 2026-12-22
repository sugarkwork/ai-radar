---
name: "Blotter"
genre: "3d-motion"
url: "https://github.com/bradley/Blotter"
repo: "bradley/Blotter"
license: "unknown"
stars: 3087
language: "JavaScript"
created: "2016-02-22"
updated: "2020-07-28"
forks: 198
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10967
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135466152302350690"]
fetched_at: "2026-12-22T22:50:53.579768+00:00"
---

# Blotter

## 出来ること

- 公式READMEによると、BlotterはGLSLシェーダーを利用したWeb向けテキストエフェクトを描画・操作するJavaScript APIです。既成のmaterialを使うほか、GLSLを書かずにエフェクトを設定でき、独自materialを作成する方法はWikiに案内されています。描画されたテキストはcanvas要素となるため選択できず、READMEはタイトルや見出しなどへの利用を勧めています。

## 目的・背景

- CSSの標準的なテキスト効果に加え、より遊びのある表現をWeb上で作る選択肢として説明されています。

## 依存関係

- READMEはThree.jsとUnderscore.jsが必要と説明しています。すでにプロジェクトで読み込んでいる場合は、GruntfileのdefFiles配列から該当ファイルを外して再ビルドする手順が示されています。

## 実行条件

- READMEの利用例はHTMLにBlotter本体とmaterialを読み込み、ブラウザー上で実行する構成です。実行可能なブラウザーやOSの対応範囲はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: blotter.min.jsと利用するmaterial（例: channelSplitMaterial.js）を用意してHTMLに読み込みます。Blotter.Text("Hello", {family: "serif", size: 120, fill: "#171717"})でテキストを作り、new Blotter.ChannelSplitMaterial()でmaterialを作成。new Blotter(material, {texts: text})からforText(text)でscopeを取得し、scope.appendTo(document.body)でページに追加します。

## 変更履歴

- 2026-12-22: 初回登録
