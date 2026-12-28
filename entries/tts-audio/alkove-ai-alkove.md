---
name: "Alkove"
genre: "tts-audio"
url: "https://github.com/alkove-ai/alkove"
repo: "alkove-ai/alkove"
license: "Apache-2.0"
stars: 126
language: "Rust"
created: "2026-10-18"
updated: "2026-12-20"
forks: 14
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16990
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値（AMIでの他者音声の混入低減、ウェイクワードのrecall、応答時間短縮など）はプロジェクト側の報告であり、この精査では独立検証していない。README記載のbench資料にデータセットとプロトコルがあるとの説明はあるが、資料本文は確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125561477012546006"]
fetched_at: "2026-12-28T23:12:28.839544+00:00"
---

# Alkove

## 出来ること

- READMEは5モデルを紹介している。Focusは利用者の声を残し、ノイズ・音楽・他者の声を除去する機能、Cueは発話とターン終了の検出、Spotは入力したウェイクワードやコマンドの検出、Lexは単語の発音候補生成、Timbreは声紋の作成と比較を担うと説明されている。SDKの利用先としてブラウザ、Python、Android、iOS、React Native、Flutterが挙げられている。

## 目的・背景

- オンデバイスで動作する音声モデルとSDKを提供し、音声エージェント向けの入力処理を行うプロジェクト。READMEはサーバー、キー、テレメトリを使わないと説明している。

## 依存関係

- READMEにはnpm、PyPI、Android用Maven、Swift Package Manager、Flutterの導入例がある。モデル重みはHugging Faceから一度ダウンロードしてsha256確認後にキャッシュすると記載されている。個別の実行環境・依存条件は利用するSDKと統合先による。

## 実行条件

- READMEにある対応先はブラウザ、Python、Android、iOS/macOS、React Native、Flutter。READMEは近距離マイクで1人を対象とする利用を想定し、出力音声は16 kHzで最大8 kHzまでの音声帯域と説明している。プレビュー版（0.x）ではマイナー更新でAPIが変わる可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザでは `npm install alkove` 後、`createCallInput()` で入力を作成し、`pc.addTrack(input.track)` でトラックを追加する例がある。ウェイクワードは `Spot.compile('Hey Nova', { lang: 'en' })` で語をコンパイルし、`createWakeListener({ words: [word] })` を使う例が示されている。Android、iOS、Python等の導入例もREADMEに掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
