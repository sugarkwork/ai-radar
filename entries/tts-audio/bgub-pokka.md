---
name: "Pokka"
genre: "tts-audio"
url: "https://github.com/bgub/pokka"
repo: "bgub/pokka"
license: "unknown"
stars: 98
language: "Python"
created: "2026-11-24"
updated: "2026-12-23"
forks: 10
open_issues: 9
commits_30d: 37
commit_cadence: "daily"
commits_90d: 38
size_kb: 12934
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、投稿文の「コードと重みはApache-2.0」という主張はREADMEで裏付けられていない。重みの利用条件も不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135931451694878774"]
fetched_at: "2026-12-24T04:10:33.548822+00:00"
---

# Pokka

## 出来ること

- READMEによると、Pokkaは複数言語のテキスト音声合成（TTS）で、ゼロショット音声クローニングと40種類の内蔵音声を提供する。Pokkaは25言語、Pokka Miniは上位15言語に対応すると記載されている。推論用のRustランタイムはMetal、WebGPU、CPU SIMD、ブラウザーWASMに対応。作者記載のM4 ProベンチマークはREADME内の値であり、独立実測ではない。

## 目的・背景

- READMEでは、ローカルで日常的な音声読み上げ、音声アシスタント、アクセシビリティ、端末上のアプリに使うことを想定している。演技的な感情制御、歌唱、非音声効果音、音声から音声への対話は対象外と説明されている。

## 依存関係

- Python APIは既定で統合Rustランタイム（`pokka._native`）を使用し、推論にPyTorchまたはMLXを必要としないとREADMEに記載。日本語用には任意のCJK追加パッケージ（`pokka-tts[cjk]`または`pyopenjtalk-plus`）を案内している。ソースからインストールする場合はRustとCargoが必要。

## 実行条件

- READMEではPython 3.12以降の事前ビルドwheelをmacOS（Apple Silicon）、Linux（x86_64、aarch64）、Windows（x64）向けに案内している。Metal、WebGPU、CPUの各バックエンドを記載。PokkaのQ8バンドルは497 MB、Miniは162 MB、Web向けスリム版は143 MBとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、`pip install pokka-tts`で導入し、Pythonで`from pokka import PokkaTTS`を読み込んで`PokkaTTS.from_pretrained("bgub/pokka", variant="pokka")`を作成し、`tts.generate(..., lang="en", voice="en-gb-m")`で音声を生成する。日本語を使う場合はCJK追加パッケージを導入する。

## 変更履歴

- 2026-12-24: 初回登録
