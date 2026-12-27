---
name: "Chop"
genre: "video-gen"
url: "https://github.com/ReedG20/chop"
repo: "ReedG20/chop"
license: "AGPL-3.0"
stars: 114
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 20
open_issues: 7
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2360
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・条件はプロジェクトの説明に基づく。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/yttySs/status/2137009735773893088"]
fetched_at: "2026-12-27T09:06:21.897453+00:00"
---

# Chop

## 出来ること

- Mac上で動画を編集するアプリ。自然言語で変更を指示したり、フレームやタイムライン範囲にコメントしたりできる。トリム、分割、移動、スタイル変更をタイムライン上で手動操作でき、編集スタイルを保存して別の動画に適用できるとREADMEに記載されている。

## 目的・背景

- 既存のClaude CodeまたはCodex CLIと連携し、ユーザー自身のプランで動画編集を行うことを想定したツール。プロジェクト、素材、下書きはMac上のフォルダに保存されるとREADMEに記載されている。

## 依存関係

- 配布アプリはメディア処理ツールを含み、Homebrewや別途のPythonインストールは不要とREADMEに記載。エージェントCLIは別途必要。ソースからビルドする場合はBun、Node.js 22.19以降、FFmpeg（ffprobeを含む）、Xcode 26以降が必要。

## 実行条件

- 配布アプリはApple silicon向けで、macOS 14以降が対象。エージェント利用にはCodexまたはClaude Code CLIのセットアップと別途サインインが必要。サンプルプロジェクトはエージェントやChopアカウントなしでも試せるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトからMac向けアプリを入手し、ディスクイメージ内のChopをApplicationsへ移して起動する。初回画面でサンプルプロジェクトを開くか、CodexまたはClaude Codeを設定する。

## 変更履歴

- 2026-12-27: 初回登録
