---
name: "awa-tts"
genre: "tts-audio"
url: "https://github.com/sizumita/awa-tts"
flags: ["unverified"]
risk_notes: "モデルサイズ、音質、推論速度、G2P精度などの数値はREADMEの作者記載であり、独立した実測や再現性は未確認。README上でライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "sizumita/awa-tts"
stars: 37
forks: 0
open_issues: 0
size_kb: 10307
language: "Python"
created: "2026-12-27"
updated: "2026-12-28"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:43:46.995289+00:00"
---

# awa-tts

## 出来ること

- 日本語のひらがな・カタカナ入力から音声を合成するTTSと、漢字混じり文を読み・アクセントに変換するG2Pを提供するとREADMEは説明している。CLIで両エンジンを連結する例と、ブラウザ上で動かすWASMデモが記載されている。

## 目的・背景

- READMEは、音声モデルを500 B・754 B・2,016 B、スタンドアローン漢字G2Pモデルを5,619 Bとする小型化を掲げる。記載されたサイズ・速度・音質に関する説明は作者の主張で、独立検証済みの結果ではない。

## 依存関係

- READMEのビルド手順では、WASM再ビルドにLLVM clang++とwasm-ldが必要とされる。漢字G2Pはスタンドアローンモデルのほか、macOS CFStringTokenizer、Windows IFELanguage、外部コマンド（例: MeCab）を使う構成が記載されている。

## 実行条件

- READMEにはmacOS/Linuxでのネイティブビルド例と、WASMデモのローカル起動例がある。G2Pのバックエンド別対応環境として、CFStringTokenizerはmacOS/iOS、IFELanguageはWindows、外部コマンドはLinux/POSIX/Windowsと記載。実際の環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、macOS/Linuxで `make native` を実行後、ひらがな・カタカナ入力は `./awa-tts models/awa-voice-2kb.k2fn "はじめまして。" out.wav` の形式で合成する。漢字混じり文では `--g2p ./awa-g2p models/awa-g2p-5kb.ag2u models/awa-voice-2kb.k2fn "今日もいい天気ですね。" out.wav` の形式を使う。

## 変更履歴

- 2026-12-28: 初回登録
