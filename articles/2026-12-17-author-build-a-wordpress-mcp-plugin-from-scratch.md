---
name: "Build a WordPress MCP plugin from scratch"
genre: "article"
url: "https://getbutterfly.com/build-a-wordpress-mcp-plugin-from-scratch/"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cipriangb/status/2133888048941117820"]
fetched_at: "2026-12-23T12:36:06.653977+00:00"
---

# Build a WordPress MCP plugin from scratch

## テーマ

- WordPressの投稿・固定ページをMCP経由で操作するプラグインの構築。HTTPS、WordPress 6.2以上、PHP 8.5以上、InnoDB、リビジョン有効化を前提とする。プラグインの各PHPファイルを配置し、設定画面で接続と必要な権限を有効化する。OAuthとPKCEに対応するMCPクライアントで接続し、ステージングで下書き作成・編集・権限・復旧を確認する。

## 著者の主張

- Ciprian Popescuは、WordPress内のモデルAPIキー、Composer、独立したNodeプロセスを使わず、WordPressの認証と権限で投稿・固定ページの操作を制御する構成を説明している。公開、削除、カスタムフィールドなどは個別に有効化する設計。

## 裏取り・注意点

- unverified。記事とリンク先READMEに構築手順、必要環境、権限設定を確認。実用性・再現性は未確認。著者は生HTMLを受け付けるため、信頼できるクライアントとテスト用コンテンツでの検証を推奨している。公開済みコンテンツの編集は初期状態で無効。完全削除は取り消せない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者の記事 https://getbutterfly.com/build-a-wordpress-mcp-plugin-from-scratch/ （公開一覧は2026-12-17、記事見出しの更新日は2026-12-18）。記事からリンクされたソースとREADME https://github.com/wolffe/content-mcp 。

## 変更履歴

- 2026-12-23: 初回登録
