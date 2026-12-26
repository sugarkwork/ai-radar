---
name: "Antigravity Tools"
genre: "model-serving"
url: "https://github.com/lbjlaq/Antigravity-Manager"
repo: "lbjlaq/Antigravity-Manager"
license: "unknown"
stars: 35889
language: "Rust"
created: "2025-11-26"
updated: "2026-12-26"
forks: 3721
open_issues: 1472
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 134433
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できるのはAntigravity/Gemini形式への変換と対応ルートの説明まで。投稿にあるClaude CodeからGoogle Geminiモデルを呼び出す具体的な互換性や、配額・アカウント切替等の詳細は、提示されたREADME本文の範囲では確認できない。動作を独立検証したものではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2133108114010599708"]
fetched_at: "2026-12-26T03:59:17.109637+00:00"
---

# Antigravity Tools

## 出来ること

- Antigravityアカウントを管理し、対応するAIクライアント向けにローカルゲートウェイを提供する。READMEにはOpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini互換APIルート、モデル名の対応付け、アカウント選択や優先度設定、リクエストログ等が記載されている。デスクトップアプリのほか、Docker、ヘッドレスLinux/Windows、Android Termuxでのデプロイに対応すると説明されている。

## 目的・背景

- 既存のアカウントプールを対応クライアントから利用し、アカウント状態、ルーティング、リクエスト監視をローカルゲートウェイにまとめることを目的としている。ゲートウェイはクライアント要求を対応するAntigravity/Gemini形式へ変換するとREADMEにある。

## 依存関係

- READMEはTauri v2、Rustバックエンド、Reactフロントエンドを掲げている。依存ライブラリの詳細は提示されたREADME本文の範囲では確認できない。

## 実行条件

- READMEはデスクトップ実行に加え、Docker、ヘッドレスLinux/Windows、Android Termuxでのデプロイを案内している。各環境の詳細な要件は提示されたREADME本文の範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、GitHub Releasesから安定版を取得するか、Installationの手順を参照して導入する。投稿にあるmacOSのHomebrewコマンドは、提示されたREADME本文の範囲では照合できない。

## 変更履歴

- 2026-12-26: 初回登録
