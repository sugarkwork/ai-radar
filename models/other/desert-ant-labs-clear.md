---
name: "Clear"
genre: "other"
url: "https://huggingface.co/desert-ant-labs/clear"
model: "desert-ant-labs/clear"
license: "other"
downloads: 15522
likes: 74
created: "2026-05-14"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "モデルカードの効果・性能の説明は配布者による記載であり、独立した実測結果とは区別する。ライセンスは配布元の独自識別子 `desert-ant-labs-source-available`。具体的な利用条件はライセンス資料で確認してください。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136598701627908558"]
fetched_at: "2026-12-26T09:55:12Z"
---

# Clear

## 出来ること

- 配布者の説明では、音声のノイズ抑制、残響低減、音量正規化を行い、48 kHz音声を出力する。音楽・効果音など音声以外の音はノイズとして扱い、抑制対象になる。話者分離、文字起こし、声の変更や複製は行わないと記載されている。

## 目的・背景

- 配布者は、録音環境の雑音や部屋鳴りがある音声を、ポッドキャスト、動画制作、音声アプリなどで扱う用途を挙げている。モデルカードではオンデバイス実行を掲げている。

## 収録ファイル

- モデルカードには `clear-studio` と `clear-natural` の2種類が記載されている。各Ant Kernels形式の重みファイルは24 MB。配布者によると両モデルは同じサイズ・速度で、SDKは選択されたモデルのみをダウンロードする。

## 実行条件

- モデルカードの記載では、対象環境はApple系（Core ML）、Android、Linux、Windows、ブラウザー、Node.js。Swift SDKはiOS 18以降、macOS 15以降、tvOS 18以降、visionOS 2以降。AndroidはAPI 24以降（arm64-v8a、x86_64）。Linux・Windowsはarm64およびx86_64。ブラウザーはWebAssembly。Node.js向けネイティブビルドはlinux-x64、linux-arm64、darwin-arm64。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の導入例：Swiftは `https://github.com/Desert-Ant-Labs/desert-ant-core.git` の7.1.1以降をSwift Packageとして追加し、`Clear`製品をターゲットに加える。KotlinはBOM `ai.desertant:bom:7.1.1` と `ai.desertant:clear` を依存関係に追加。JavaScriptは `npm i @desert-ant-labs/clear`。処理例はSwiftの `try await clear.enhance(path: "in.wav", to: "out.wav")`、Kotlinの `clear.enhance(samples, 48_000.0)`、JavaScriptの `await clear.enhance(samples, 48_000)`。JavaScriptの通常importはブラウザー向け、Node.jsでは `/native` サブパスを使うと記載されている。モデル重みは初回利用時にHugging Faceからダウンロードしてキャッシュすると説明されている。

## 変更履歴

- 2026-12-26: 初回登録
