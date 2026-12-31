---
name: "Mundus Dev"
genre: "other"
url: "https://github.com/speridlabs/mundus-dev"
repo: "speridlabs/mundus-dev"
license: "unknown"
stars: 158
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 14
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 5322
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Mundus Dev」ライセンスへのリンクを示していますが、ライセンス本文は入力に含まれていません。利用条件は未確認です。README記載の生成時間・対応環境・出力品質は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/crazyMLguy/status/2138380582220644552"]
fetched_at: "2026-12-31T05:27:15.910561+00:00"
---

# Mundus Dev

## 出来ること

- テキスト、1〜4枚の写真、または360°パノラマから3Dシーンを生成するPythonプロジェクト。READMEは、出力をSuperSplatで閲覧でき、PLY形式はBlenderなどに読み込めると説明しています。

## 目的・背景

- READMEでは、Mundus Devをローカルのコンシューマー向けGPUで実行するオープン版の3D world modelと説明しています。fastは開始地点から見える範囲、devは隠れた範囲も生成するとされています。

## 依存関係

- README記載の要件はLinux（x86-64）、メモリ24 GB以上のNVIDIA GPU、ドライバー580以降、uv、Cコンパイラー（gcc）です。devではシステムメモリ64 GBを推奨し、32 GBでも動作すると記載されています。

## 実行条件

- READMEによると、初回実行時にfastは20 GB、devは64 GBをダウンロードします。パノラマ入力は正距円筒図法、縦横比2:1、幅2048ピクセル以上が必要です。READMEには、生成シーンの隠れた範囲は実測ではなく、実在場所の測量には使わないこと、シーンは静的であることも記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例：`git clone https://github.com/speridlabs/mundus-dev.git`、`cd mundus-dev`、`uv sync`を実行し、`uv run python -m mundus.sample --variant fast --out lake/ --prompt "a quiet alpine lake at dawn, a wooden pier" --seed 7`で生成します。出力例の`lake/world.sog`はSuperSplat editorで開きます。

## 変更履歴

- 2026-12-31: 初回登録
