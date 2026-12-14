---
name: "Mecari"
genre: "other"
url: "https://github.com/google/mecari"
repo: "google/mecari"
license: "Apache-2.0"
stars: 257
language: "C++"
created: "2026-10-23"
updated: "2026-12-13"
forks: 8
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 9
size_kb: 961
archived: false
flags: ["unverified"]
risk_notes: "READMEはモデルの実行速度や精度の数値を示していない。WebAssemblyデモの存在は記載されているが、ブラウザでの実用性能は未確認。モデルの学習データは非公開。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/izutorishima/status/2131900060426539370"]
fetched_at: "2026-12-14T03:39:59.119833+00:00"
---

# Mecari

## 出来ること

- 日本語テキストのトークン分割と発音推定を同時に行い、モデルによってはピッチアクセント句の境界とアクセント核も推定する。数値・日付・時刻・分数・比率・金額・助数詞などの読み上げ、外国語文字からかなへの変換にも対応する。出力はひらがなで、カタカナ変換用関数も提供される。READMEによれば、`readings`モデルは伝統的なふりがな、`prons`モデルはTTS用、`tenji`モデルは点字向け読みを用途としている。

## 目的・背景

- 形態素解析器ではなく、品詞などの形態素特徴を使わずに発音注釈付きデータから学習できる設計。注釈が部分的なデータにも対応し、公開済みモデルを独自データで追加学習できるとREADMEに説明されている。モデルは標準語（東京方言）を対象とする。

## 依存関係

- ビルドにはBazelとC++20対応のClangツールチェーンが必要。READMEではGloopへの依存のため現状Clangのみ対応と説明されている。

## 実行条件

- C++20のC++ライブラリ。READMEはCPU上で動作しスレッドセーフで、モデルをメモリマップできると説明している。WebAssemblyによるクライアント側デモも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対話型デモは https://google.github.io/mecari/ 。ローカルでのWebAssemblyデモのビルド・実行手順はリポジトリ内の `mecari/web_demo/README.md` を参照。プロジェクトのビルド・テストコマンドは `bazel test //...`。

## 変更履歴

- 2026-12-14: 初回登録
