---
name: "piper-plus"
genre: "tts-audio"
url: "https://github.com/ayutaz/piper-plus"
repo: "ayutaz/piper-plus"
license: "MIT"
stars: 248
language: "Python"
created: "2025-03-22"
updated: "2026-12-08"
forks: 30
open_issues: 138
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 770749
archived: false
flags: ["unverified"]
risk_notes: "READMEではRaspberry Pi実機で日本語発話を確認したという投稿者の紹介があるが、対象機種・手順・条件はこの資料では確認できない。投稿者の紹介として扱い、独立した実機検証とはみなさない。READMEのベンチマーク値も記載された測定条件下の値であり、一般環境での性能を保証しない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ayousanz/status/2129824523210142100"]
fetched_at: "2026-12-08T07:38:13.901458+00:00"
---

# piper-plus

## 出来ること

- READMEは、VITSベースのニューラルTTS、8言語のG2P・音素化（日本語・英語・中国語・スペイン語・フランス語・ポルトガル語・スウェーデン語・韓国語）、現行の学習済みモデル6言語による合成を説明している。日本語向け機能としてOpenJTalk統合や韻律情報などを挙げる。Python、Rust、Go、C#、WASM、C++などのランタイム・インターフェースも案内されている。

## 目的・背景

- Piperを基に、日本語対応、音質、学習機能を強化するプロジェクトとしてREADMEで紹介されている。READMEはMITライセンスを掲げ、商用・組込み利用にも適すると述べている。

## 依存関係

- READMEによると、v2.0.2の英語G2P推論コードはg2p-en由来の実装を同梱し、外部のg2p-en、Distance、espeak-ngを不要としている。READMEだけでは個別の実行環境全体の依存関係は特定できない。

## 実行条件

- READMEのv2.0.0移行案内では、Docker既定イメージはCUDA 12.8、Ubuntu 24.04、Python 3.13で、ホストNVIDIAドライバーR570以上が必要とされる。Python import/CLI名はpiper_plus / piper-plusに変更されたと記載。READMEはPyPIからの導入方法と、Python以外の複数ランタイムも案内している。

対応言語: G2P・音素化: 日本語、英語、中国語、スペイン語、フランス語、ポルトガル語、スウェーデン語、韓国語。現行学習済みモデルによる音声合成: 6言語（README記載はJA/EN/ZH/ES/FR/PT）。（出典: https://github.com/ayutaz/piper-plus）
日本語対応: 日本語G2P・音素化と日本語TTS機能をREADMEが明記。現行学習済みモデルの対応言語一覧にも日本語が含まれる。（出典: https://github.com/ayutaz/piper-plus）

## 最短手順

- README記載のPython導入例は `pip install piper-plus`。v2.0.0移行案内には、公開版2.0.2への更新例 `pip install --upgrade "piper-plus[cpu]==2.0.2"` がある。必要な音声モデルの取得・指定など、合成までの完全な手順は添付READMEの提示部分から確認できない。

## 変更履歴

- 2026-12-08: 初回登録
