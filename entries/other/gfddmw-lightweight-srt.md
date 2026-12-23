---
name: "Lightweight-SRT"
genre: "other"
url: "https://github.com/gfddmw/Lightweight-SRT"
repo: "gfddmw/Lightweight-SRT"
flags: ["unverified"]
risk_notes: "性能・プライバシーに関する説明とベンチマークは作者の報告。独立した実測は未確認。音声読み上げの端末側要件は添付READMEから確定できない。"
stars: 71
forks: 3
open_issues: 1
size_kb: 884721
language: "Python"
created: "2026-01-15"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 24
commits_90d: 25
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fhwofjow51260/status/2133907452487991313"]
fetched_at: "2026-12-23T10:57:49.519453+00:00"
---

# Lightweight-SRT

## 出来ること

- 作者の説明では、Androidのカメラ映像から中国手話の骨格を抽出し、手話の認識結果を自然な中国語文に変換する。対面表示とTTSの画面も紹介されている。

## 目的・背景

- 手話認識を端末内で処理するための構成。READMEでは映像をアップロードせず、APIキーを使わない設計と説明されている。

## 依存関係

- CameraX、MediaPipe Holistic、ONNX Runtime Mobile 1.20.0を使用。認識にはINT8 ST-GCN/ConformerとXNNPACK、文章生成には中国語T5を使用する。

## 実行条件

- Android 7.0以上（API 24以上）。モデルはAPKに同梱されると説明されている。作者の端末評価では50動画の全処理が完了し、WERは29.45%だった。実環境全般の精度を保証する値ではない。

対応言語: 中国手話の認識と中国語文生成。その他の自然言語への対応は不明。（出典: https://github.com/gfddmw/Lightweight-SRT）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesでv0.9.0-android-int8-xnnpackのAPKを取得し、Android端末にインストールする。必要なら機内モードに切り替え、カメラの前で手話を行う。

## 変更履歴

- 2026-12-23: 初回登録
