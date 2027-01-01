---
name: "SVG Scope Check"
genre: "other"
url: "https://github.com/itsdways/svg-scope-check"
repo: "itsdways/svg-scope-check"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:54:00.585916+00:00"
---

# SVG Scope Check

## 出来ること

- 複数のインラインSVGを含む静的HTMLなどを検査し、SVGと通常のHTMLをまたぐID重複、ローカル参照の未解決・曖昧さ、重複IDの最初の宣言が別のSVGやSVG外にある可能性を報告します。対象は塗りなどの属性内の `url(#id)`、`href` / `xlink:href`、対応するARIA ID参照です。単独SVG XMLの `scope` コマンドは、対応範囲の参照を書き換えて標準出力に出します。READMEは、スタイルシートやスクリプト等の警告、未対応構文を含む入力をスコープ処理で拒否する制約も説明しています。

## 目的・背景

- インライン化したアイコンやコンポーネント間でSVGフラグメントIDが重複し、グラデーション、マスク、クリップパス、`<use>`参照が競合する問題を、組み立て後の静的マークアップで事前検査するCLIです。READMEはRemotionの報告例を背景として挙げますが、このツールはRemotionのパッチではなく、レンダラーの問題を解決する保証もないと明記しています。CSSや動的DOM、ブラウザー描画結果は検証対象外です。

## 依存関係

- 通常のCLI利用に追加パッケージ、APIキー、ネットワーク接続、有料サービスは不要とREADMEに記載されています。任意のブラウザー回帰確認にはローカルのChrome/ChromiumとPillowが必要です。

## 実行条件

- Python 3.10以降。通常の `check` と `scope` はローカルで実行します。任意のブラウザースモークテストはChrome/ChromiumとPillowを使い、標準外の場所にあるChromeは `CHROME_BIN` で指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python3 svg_scope_check.py check examples/broken.html` で付属の問題例を検査し、`python3 svg_scope_check.py check exported-preview.html --json` でJSON出力します。単独SVGのスコープ処理は `python3 svg_scope_check.py scope examples/badge-red.svg --prefix summit > summit.svg`。各DOMインスタンスには異なるprefixを指定します。READMEでは、終了コード0は重大な検出なし、1は重複・欠落・曖昧な参照、2は入力や未対応スコープ構文のエラーと説明しています。PASSでも警告が残る場合があります。

## 変更履歴

- 2027-01-01: 初回登録
