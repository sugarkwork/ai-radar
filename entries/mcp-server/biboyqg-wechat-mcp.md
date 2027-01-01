---
name: "WeChat MCP"
genre: "mcp-server"
url: "https://github.com/BiboyQG/WeChat-MCP"
repo: "BiboyQG/WeChat-MCP"
license: "MIT"
stars: 366
language: "Python"
created: "2025-12-04"
updated: "2026-12-29"
forks: 107
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6769
archived: false
flags: ["unverified"]
risk_notes: "README記載のUI対応は英語または簡体字中国語。日本語UIへの対応はREADMEで確認できない。投稿者による「読取や返信でマウスを奪わない」等の説明は独立実測ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:57:55.524016+00:00"
---

# WeChat MCP

## 出来ること

- READMEによると、WeChatのチャット一覧・メッセージ・履歴・プロフィール等の読み取り、チャット内メディアの保存、リンク本文の取得、返信・転送、連絡先やグループ情報の編集、Momentsの閲覧・操作・投稿をMCPツールから行える。転送や一部操作は確認フラグまたはdry runに対応する。チャットを開く操作は既読にし、一覧取得とメッセージ検索はチャットを開かない。

## 目的・背景

- macOS上のWeChatをローカルMCPサーバー経由でエージェントから操作するプロジェクト。READMEは、Apple Vision OCRによるバックグラウンド読取とウィンドウ経由の入力を説明している。これらの動作説明はプロジェクトの記載に基づく。

## 依存関係

- README記載のセットアップではuv/uvxを使用する。実行にはWeChat for MacとMCPクライアントが必要。

## 実行条件

- READMEではWeChat for Mac 4.2以降が必要で、WeChatを起動してサインインしておくこと、英語または簡体字中国語UI、ライトまたはダークモードを条件としている。ターミナルまたはMCPホストアプリにAccessibilityとScreen & System Audio Recordingの権限が必要。READMEにはClaude Code、Codex、Antigravity、Claude Desktop等の設定例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、READMEの利用クライアント向け手順でMCPサーバーを登録する。例としてCodexでは `codex mcp add wechat-mcp -- uvx --from git+https://github.com/BiboyQG/WeChat-MCP wechat-mcp` を実行し、README記載のwechatスキルを配置した後、セッションを再起動する。macOSのプライバシー設定で必要な権限を付与する。

## 変更履歴

- 2027-01-01: 初回登録
