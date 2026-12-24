---
name: "Codync"
genre: "coding-agent"
url: "https://github.com/leepokai/Codync"
flags: ["unverified"]
risk_notes: "投稿にある「主力の失敗時に予備Agentへ同一タスクを引き継ぎ、会話要約・変更ファイル・コマンド記録を渡す」挙動は、提供されたREADME本文では確認できない。README本文が途中で切れているため、非対応とは判断できず、当該挙動は未確認。"
repo: "leepokai/Codync"
stars: 2789
forks: 311
open_issues: 233
size_kb: 221041
language: "Rust"
created: "2026-03-18"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2123065556974649652"]
fetched_at: "2026-12-24T04:49:12.365361+00:00"
---

# Codync

## 出来ること

- 公式READMEによると、Claude Code、Codex、Cursor、Gemini CLIなど40以上のコーディングエージェントをボットとして使い、iPhone、デスクトップアプリ、端末から依頼できる。ボットごとにエージェントや作業フォルダを設定でき、複数ボットの同時利用やグループチャットにも対応すると説明されている。スマートフォンからの遠隔アクセス、コンピューター画面の表示・操作機能も記載されている。投稿が述べる自動フェイルオーバーと引き継ぎ情報は、提供されたREADME本文では確認できない。

## 目的・背景

- READMEは、スマートフォンから作業セッションや実行環境を探す手間を減らし、名前付きのボットにメッセージを送る形でコーディングエージェントへ作業を委任する目的を説明している。

## 依存関係

- READMEによると、利用するコーディングエージェントは利用者自身のコンピューター上で動作し、利用者が既にサインインしているプロバイダーのプランを使う。Codyncが利用者のログイン情報でプロバイダーAPIを呼び出すことはないと記載されている。

## 実行条件

- README記載の構成は、Rust製ホストがmacOS・Windows・Linuxで動作し、デスクトップアプリはElectron、iPhoneアプリはSwiftUI。READMEにはiOS 18以上、macOS 14以上、Windows x64、Linux x86_64・arm64の表示がある。各エージェント自体の導入条件は、提供されたREADME本文からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された概要手順は、対応する端末にCodyncを導入し、利用するコーディングエージェントをボットとして選び、チャットから依頼すること。iPhoneからコンピューターへ接続する場合は、READMEによるとアプリでコンピューターを選び「Ask for access」を押し、そのコンピューター側で6桁コードを確認する。

## 変更履歴

- 2026-12-24: 初回登録
