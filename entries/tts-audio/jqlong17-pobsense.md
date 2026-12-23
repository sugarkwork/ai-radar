---
name: "PobSense"
genre: "tts-audio"
url: "https://github.com/jqlong17/pobsense"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿のv0.1.0・3.72 MBに対し、添付READMEはv0.1.3・3.76 MBと記載。対象版の記載をREADMEに合わせた。 商用クライアント本体のライセンス範囲は不明。価格・性能・通信量は作者の説明であり独立検証していない。"
repo: "jqlong17/pobsense"
stars: 1
forks: 0
open_issues: 0
size_kb: 415
language: "unknown"
created: "2026-12-21"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135629838287524100"]
fetched_at: "2026-12-23T22:03:22.925800+00:00"
---

# PobSense

## 出来ること

- 作者によると、CoreMLによるローカル音声入力、話者の声紋表示と匿名化、24時間タイムライン、会議区間の記録が可能。MCPまたはCLIを介して外部AIが作成した議事録を保存できる。

## 目的・背景

- 音声のローカル処理と、会議記録をローカルに蓄積するためのmacOS向け商用アプリ。公式リポジトリはリリース配布と不具合報告を扱う。

## 依存関係

- READMEではRust、Swift、Apple CoreMLを使用すると説明。初回に約208 MBのオフラインモデルを取得する。追加の依存ライブラリは不明。

## 実行条件

- macOS 15以上、Apple Siliconが必要。初回案内にはマイク、システム音声、アクセシビリティの状態確認がある。README記載のPro試用は7日間、登録・カード不要。終了後は日50回の中英短文入力、範囲スクリーンショット、当日タイムライン閲覧が残る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDMGリンクから取得し、初回起動案内に従って必要な権限を確認する。SHA-256検証付きモデル取得を行い、右Commandキーを押しながら試しに話す。議事録連携にはタイムラインの「复制给 AI」を利用する。

## 変更履歴

- 2026-12-23: 初回登録
