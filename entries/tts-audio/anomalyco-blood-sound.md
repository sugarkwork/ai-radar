---
name: "blood-sound"
genre: "tts-audio"
url: "https://github.com/anomalyco/blood-sound"
repo: "anomalyco/blood-sound"
license: "MIT"
stars: 414
language: "C"
created: "2027-01-01"
updated: "2027-01-02"
forks: 23
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26115
archived: false
flags: ["unverified"]
risk_notes: "READMEではバージョン0.4.0をearlyとし、1.0前は後方互換性がないと説明。Blood 0.0.30を対象とする。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2138911430858702941"]
fetched_at: "2027-01-02T09:26:51.726806+00:00"
---

# blood-sound

## 出来ること

- Bloodで記述されたコード主体の音声制作ツール。READMEは、物理モデル音源、シンセ、効果音、音声合成・修復、エフェクト、MIDIやJSON CueSheetからのレンダリング、DAWプラグインを挙げている。README記載の機能であり、独立した動作確認は行っていない。

## 目的・背景

- READMEによると、サンプル音源や音声ファイルを使わず、ノートをコードで合成する。生成結果の検査とPNG表示機能もある。

## 依存関係

- README記載: Blood 0.0.30、Clang、lld。WebAssemblyビルドにはwasm-ldも必要。

## 実行条件

- README記載: Linux x86_64で利用可能。blood-pianoとBlood Piano.appはApple Silicon搭載macOSが必要。コンパイラ要件はmacOS arm64でApple Clang 17以降、Linux arm64でClang 18以降、x86_64でClang 16以降。DAWプラグインはCLAP、VST3、AUv2（macOS arm64）、LV2（Linux）を記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリを取得して `./scripts/sounds render dsl_demo target/combo.wav` を実行し、続けて `./scripts/sounds spec target/combo.wav target/combo.png` を実行する。READMEは前者がWAVを生成し、後者が波形・スペクトル・ラウドネスを画像化すると説明している。

## 変更履歴

- 2027-01-02: 初回登録
