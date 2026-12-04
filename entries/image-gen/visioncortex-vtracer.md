---
name: "VTracer"
genre: "image-gen"
url: "https://github.com/visioncortex/vtracer"
repo: "visioncortex/vtracer"
stars: 7631
forks: 526
open_issues: 14
size_kb: 41136
language: "Rust"
created: "2020-10-23"
updated: "2026-11-27"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 33
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:37:58.248734+00:00"
---

# VTracer

## 出来ること

- JPGやPNGなどのラスター画像をSVGへ変換します。カラー画像、写真、高解像度スキャン、ピクセルアートを扱うとREADMEに記載されています。CLIでは白黒向けプリセット、適応的しきい値、領域形成方式、曲線簡略化、固定パレットなどを指定できます。README記載の機能説明であり、個別画像での品質や速度は確認していません。

## 目的・背景

- 高解像度の歴史的設計図スキャンの処理を想定して開発され、低解像度のピクセルアートにも対応するとREADMEは説明しています。READMEはPotraceやAdobe Illustrator Image Traceとの出力比較についても主張していますが、比較結果は独立に検証していません。

## 依存関係

- READMEにはCLIのソースインストール方法として`cargo install vtracer-cli`が記載されています。ライブラリはRust、Python、JavaScript向けの配布形態が案内され、Python版はpyo3とmaturinを使うネイティブ拡張、Node.js版はネイティブ依存のないWebAssemblyビルドと説明されています。

## 実行条件

- READMEにはWindows、macOS、Linux向けデスクトップアプリの配布リンクと、リリースからのCLIバイナリ入手方法があります。CLIの例は`./vtracer input.jpg output.svg`の形式で入力ラスター画像と出力SVGを指定します。ソースからCLIを導入する場合はRustのCargoを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、`cargo install vtracer-cli`でCLIを導入し、`vtracer input.jpg output.svg`で変換します。白黒線画向けには`vtracer input.jpg output.svg --preset bw`、不均一な照明のスキャン向けには`vtracer scan.jpg output.svg --clustering bw --adaptive`の例があります。

## 変更履歴

- 2026-12-04: 初回登録
