---
name: "VoxFoundry"
genre: "tts-audio"
url: "https://github.com/TideSparrow/VoxFoundry"
repo: "TideSparrow/VoxFoundry"
license: "MIT"
stars: 8
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-26"
forks: 1
open_issues: 0
commits_30d: 71
commit_cadence: "daily"
commits_90d: 71
size_kb: 261958
archived: false
flags: ["unverified"]
risk_notes: "音声品質や記載された機能の実用性は独立検証していない。README抜粋は「How It Compares」節の途中で終わっており、記載範囲外の条件は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cunlegetu/status/2132690864614846899"]
fetched_at: "2026-12-26T10:55:10.702581+00:00"
---

# VoxFoundry

## 出来ること

- 作者のREADMEによると、Markdownやテキストから音声を合成し、MP3・SRT・VTT・cues.json・HTMLプレイヤーを出力できる。段落単位で音声を指定し、変更のない段落はキャッシュを再利用する機能も記載されている。ローカル音声クローンはF5-TTS MLX、F5-TTS PyTorch、またはローカルHTTPサーバーを利用する構成として説明されている。

## 目的・背景

- READMEでは、310以上のMicrosoft Edge Neural音声を扱うローカル優先の音声ワークステーションと説明されている。APIキー不要との記述もあるが、音声エンジンの提供条件や利用上の制約は提示された抜粋だけでは確認できない。

## 依存関係

- README記載では標準利用にPython・Nodeのセットアップは不要。ローカル音声クローンは必要に応じてランタイムとモデルを追加導入し、Apple Silicon向けMLX、PyTorch、または自己ホストHTTPエンドポイントを使う。

## 実行条件

- READMEはmacOS、Windows、Linux、Android向け配布を掲げる。ローカルクローンのハードウェア判定としてApple Silicon MLX、NVIDIA CUDA、CPUを挙げる。各OSの個別要件や対応版は提示された抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語音声合成に対応するとREADMEが説明。ローカルZH/EN音声で日本語ブロックを処理するときはMicrosoft Edgeの ja-JP-NanamiNeural に切り替える旨の記載がある。（出典: https://github.com/TideSparrow/VoxFoundry）

## 最短手順

- READMEに記載された流れ: アプリでMarkdownまたはテキストを開き、必要なら段落に `<!-- voice: zh-CN-YunxiNeural -->` の形式で音声を指定して合成する。ローカル音声クローンを使う場合は Settings → Local Voice & Clone からランタイムとモデルを導入し、音声を録音またはWAV/MP3から読み込む。出力機能としてMP3、SRT、VTT、Web Bundleが説明されている。

## 変更履歴

- 2026-12-26: 初回登録
