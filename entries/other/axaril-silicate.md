---
name: "Silicate"
genre: "other"
url: "https://github.com/axaril/silicate"
flags: ["unverified"]
risk_notes: "READMEによると、SaturationとHueの合成はProcreateと異なりPhotoshop方式。Web版はネイティブ版より遅く、合成中にUIが応答しない場合がある。macOS版は未公証。"
repo: "axaril/silicate"
stars: 78
forks: 8
open_issues: 0
size_kb: 26715
language: "Rust"
created: "2022-03-21"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 41
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122192941963694258"]
fetched_at: "2026-12-21T14:02:42.249105+00:00"
---

# Silicate

## 出来ること

- 複数の .procreate ファイルをドラッグ＆ドロップで開き、レイヤーの合成モード、マスク、不透明度の変更をライブプレビューできる。複数の画像形式に書き出せる。Windowsではエクスプローラー用サムネイルも提供する。

## 目的・背景

- Procreate作品の閲覧とアーカイブを目的とするGPU利用のレンダラー。READMEではRustとWebGPUを採用し、ネイティブ版とWeb版を提供すると説明している。SaturationとHueの合成結果はProcreateと異なる。

## 依存関係

- ソースビルドにはRustの最新stable版が必要。ネイティブビルドにはWindowsでMSVC、macOSでXcode Command Line Tools、Linuxでbuild-essentialが必要。WebビルドにはTrunkを使用する。

## 実行条件

- ネイティブ版はWindows、macOS、Linuxに対応。Web版にはWebAssemblyとWebGPUをサポートするブラウザーが必要。実験的なWebマルチスレッドビルドにはnightly、rust-src、クロスオリジン分離が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版は https://axaril.github.io/silicate/ を開く。デスクトップ版は https://github.com/axaril/silicate/releases からOS別の配布物を取得する。動作確認用の reference.procreate がリポジトリ直下にある。ファイルをビューアーにドラッグ＆ドロップする。

## 変更履歴

- 2026-12-22: 初回登録
