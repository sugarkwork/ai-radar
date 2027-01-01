---
name: "Muse OS"
genre: "other"
url: "https://github.com/fuzionix/muse-os"
repo: "fuzionix/muse-os"
license: "MIT"
stars: 484
language: "unknown"
created: "2026-12-27"
updated: "2026-12-29"
forks: 52
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 61
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・上限・安全性は作者側の説明。BUILD.mdやSPEC.mdの内容は今回の入力に含まれていないため、構築手順の詳細・実用性・再現性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2138638898871832870"]
fetched_at: "2027-01-01T17:01:34.616971+00:00"
---

# Muse OS

## 出来ること

- READMEによると、Muse Space内でデスクトップ風のファイル管理環境を提供する。仮想ワークスペースのファイル操作、アップロード・ダウンロード・ZIP出力、画像・PDF・テキスト・Markdown・動画・音声・ZIPのプレビュー、Monacoエディター、許可リスト方式の端末風コマンド、CPU・メモリ・ストレージ・稼働時間の表示などを備えると説明されている。

## 目的・背景

- Museが動作するマシンのストレージやファイルを、チャットを介さず所有者が扱えるようにすることを目的とするコミュニティプロジェクト。READMEは、実OSではなくWebページ上のデスクトップ風Muse Spaceであり、ホストOSの制御、SSH、シェル、任意プログラム実行を提供しないと説明している。

## 依存関係

- READMEには具体的な依存パッケージ一覧の記載がない。

## 実行条件

- Muse Space内で動作する構成として説明されている。READMEは、アップロード上限256 MiB/ファイルや約150 GiBのファイルシステム計測値を参照ビルドの値として挙げ、実行環境によって異なるため実環境で測定するよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、BUILD.md（含まれる場合はSPEC.mdも）をMuseに読ませ、BUILD.md記載の設定事項を所有者に確認した後、Phase 1から構築し、各段階で確認・承認するよう案内している。ガイドの変更を避けるため、latestではなくタグまたはコミットを固定するよう勧めている。

## 変更履歴

- 2027-01-01: 初回登録
