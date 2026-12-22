---
name: "XLN Audio Life"
genre: "other"
url: "https://github.com/albertof05/xln-audio-life"
repo: "albertof05/xln-audio-life"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEはMITライセンスバッジを掲示しているが、GitHub APIの取得済み値はlicense=unknown。ライセンスを確定できない。README内でもVST3とAU wrapperの更新に言及しつつ、64-bit Windows buildのみと記載しており、対象版・配布内容との整合は未確認。 READMEのMITバッジとGitHub APIのlicense=unknownが食い違っており、ライセンスは確定できない。READMEには、最新リリースの説明でVST3とAU wrapperに言及する一方、同じ文中で64-bit Windows buildのみと記載がある。対象版や配布内容との整合は未確認。 GitHub APIでライセンスを確認できていません。"
stars: 397
forks: 0
open_issues: 0
size_kb: 663
language: "Rust"
created: "2026-12-15"
updated: "2026-12-17"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134421815418352049"]
fetched_at: "2026-12-21T16:17:52.114040+00:00"
---

# XLN Audio Life

## 出来ること

- READMEの説明では、入力を録音してTakes browserに保存し、録音をループに分割してタイムライン上で曲の構成を作成できる。テイクのテンポとキーを検出し、WAV、AIFF、MIDIで書き出せる。単体のWindowsアプリとして動作し、VST3 instrumentとしてホスト内でも利用できるとされる。

## 目的・背景

- READMEは、思いついた演奏を録音してループや曲のアイデアにまとめる音楽制作ツールとして説明している。これらはREADME上の製品説明で、独立した動作確認は行っていない。

## 依存関係

- READMEには外部依存関係の具体的な一覧はない。

## 実行条件

- READMEの記載対象はWindows 10/11。単体アプリの録音・編集・書き出しにはDAW接続は不要と説明されている。VST3版を使う場合のホスト要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの移行手順では、更新前にプロジェクトフォルダーと`%APPDATA%\XLN Audio\Life`の内容を別ドライブへバックアップし、2026.2をインストールして初回起動時のフォルダー変換を受け入れる。その後、Settingsからキー割り当てとプレビュー設定のバックアップを再インポートする。これは既存2025.x環境から更新する場合の手順としてREADMEに記載されたもの。

## 変更履歴

- 2026-12-22: 初回登録
