---
name: "BlendArMocap"
genre: "3d-motion"
url: "https://github.com/cgtinker/BlendArMocap"
repo: "cgtinker/BlendArMocap"
license: "GPL-3.0"
stars: 1105
language: "Python"
created: "2021-11-30"
updated: "2025-12-01"
forks: 149
open_issues: 57
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6333
archived: false
flags: ["unverified"]
risk_notes: "公式READMEは積極的な保守が終了したと記載しています。MediaPipe検出にはアドオン設定から昇格権限でインストールする外部依存関係が必要です。投稿にある52種類の顔の動き、音声同期、手作業のキーフレーム削減については、このREADMEでは確認できません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/thegreatest_sv/status/2120902689601294738"]
fetched_at: "2026-12-07T21:43:50.711940+00:00"
---

# BlendArMocap

## 出来ること

- Blender内でMediaPipeの姿勢・手・顔・全身の検出結果を扱い、検出結果から回転データを計算してリグを駆動します。また、FreeMoCapのMediaPipeセッションデータを読み込み、検出結果をリグへ転送できます。公式READMEによると、転送用のプリセットは生成したRigify人型リグに対応しています。

## 目的・背景

- 検出結果をリグへ効率よく転送することを主な目的とするBlenderアドオンです。READMEには現在積極的な保守を継続できないとの記載があります。

## 依存関係

- MediaPipe検出には外部依存関係が必要で、READMEはアドオン設定から昇格権限でインストールできると説明しています。個別の依存パッケージやバージョンは添付READMEに記載されていません。

## 実行条件

- MediaPipe検出はBlender内で実行します。検出はストリームまたは動画を対象にできます。FreeMoCapセッションを読み込む場合はセッションディレクトリを指定します。具体的なBlenderやOSのバージョン条件は添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rigifyで人型リグを生成し、転送先としてそのリグを選択して「Transfer」ボタンを押します。独自リグ向けにする場合は、トラッキング時に生成されるコレクション内のマッピングオブジェクトのプロパティを編集し、独自設定として保存できます。

## 変更履歴

- 2026-12-07: 初回登録
