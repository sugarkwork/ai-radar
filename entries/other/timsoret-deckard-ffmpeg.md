---
name: "deckard-ffmpeg"
genre: "other"
url: "https://github.com/timsoret/deckard-ffmpeg"
repo: "timsoret/deckard-ffmpeg"
license: "unknown"
stars: 231
language: "C"
created: "2026-12-13"
updated: "2027-01-02"
forks: 15
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 461487
archived: false
flags: ["unverified"]
risk_notes: "性能値、CI結果、互換性に関する記述はREADME上のプロジェクト側の報告で、独立した実測として確認したものではない。GitHub API上のlicenseはunknown。READMEは統合ビルドをLGPL-2.1+、独自貢献をBSD-2-Clauseと説明している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Jackmudr/status/2138140272525713640"]
fetched_at: "2027-01-02T08:22:21.614812+00:00"
---

# deckard-ffmpeg

## 出来ること

- READMEによると、FFmpeg 9.1を基に、動画・音声のデコード、コンテナ処理、シーク、色変換などを最適化したフォーク。上流FFmpegとのABI互換を維持し、Linux x86_64、macOS Apple Silicon、Windows x64を対象にしていると説明されている。

## 目的・背景

- 高ビットレート再生、スクラブ、ファイル切り替え時に現れるコンテナ索引、シーク、ProResデコード、AV1シーク、10/12-bit色変換などのボトルネックを対象にしている。README掲載の性能改善値や検証結果はプロジェクト側の報告。

## 依存関係

- 添付READMEでプロジェクトの依存関係を特定できる記載は確認できない。

## 実行条件

- READMEはLinux x86_64、macOS Apple Silicon（ARM64）、Windows x64でのCIを説明している。具体的なビルド依存関係や利用者側の導入条件は、この添付READMEの記載範囲からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEには導入・ビルドの具体的な手順が含まれていないため記載しない。

## 変更履歴

- 2027-01-02: 初回登録
