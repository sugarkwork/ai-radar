---
name: "bo-anh-dien-anh-ai"
genre: "image-gen"
url: "https://github.com/hungphamwp/bo-anh-dien-anh-ai"
repo: "hungphamwp/bo-anh-dien-anh-ai"
license: "MIT"
stars: 221
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-23"
forks: 34
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 13
archived: false
flags: ["unverified"]
risk_notes: "READMEではMuseの画面変更により一括生成スクリプトの修正が必要になる場合があると説明されている。写真は第三者の画像生成サービスへ送信される。Muse経由の実用性・再現性は独立確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Chenfacai0/status/2137756745795842227"]
fetched_at: "2027-01-01T04:17:04.426069+00:00"
---

# bo-anh-dien-anh-ai

## 出来ること

- Claude Code向けスキル。1枚の写真から、同じ顔を保つ映画風ポートレートを複数作る用途としてREADMEに説明がある。5セット・40シーンを収録。Node.jsでシーンのプロンプトを出力し、参照画像を受け取れる画像生成ツールへ渡す方法と、Muse経由で生成する方法が記載されている。顔の保持や生成結果は独立実測されていない。

## 目的・背景

- 映画風ポートレートのシーン設定をまとめ、写真を使った生成やプロンプトの再利用を行うためのプロジェクト。

## 依存関係

- プロンプト出力はNode.js 22以上。一括生成はNode.js 22以上、ffmpeg、bash、muse.aiアカウントが必要。WindowsではWSLまたはGit Bashを使う手順が記載されている。

## 実行条件

- スキルをClaude Codeのskillsフォルダーへcloneして利用する。Muse経由の手順ではChromeをリモートデバッグポート付きの専用プロフィールで起動してログインする。READMEはブラウザー制御ポートを利用後に閉じるよう案内している。写真は第三者の画像生成サービスへ送信されるため、サービスの規約と保存方法を確認するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従いリポジトリを`~/.claude/skills/bo-anh-dien-anh-ai`へcloneする。プロンプトだけ使う場合は`node ~/.claude/skills/bo-anh-dien-anh-ai/scripts/ve.mjs E-tong-tai --chi-in`を実行し、表示されたプロンプトと顔写真を参照画像対応の画像生成ツールへ渡す。

## 変更履歴

- 2027-01-01: 初回登録
