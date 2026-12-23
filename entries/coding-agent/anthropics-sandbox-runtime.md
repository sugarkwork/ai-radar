---
name: "Anthropic Sandbox Runtime (srt)"
genre: "coding-agent"
url: "https://github.com/anthropics/sandbox-runtime"
repo: "anthropics/sandbox-runtime"
license: "Apache-2.0"
stars: 7805
language: "TypeScript"
created: "2025-10-20"
updated: "2026-12-23"
forks: 719
open_issues: 409
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 100
size_kb: 11339
archived: false
flags: ["unverified"]
risk_notes: "READMEはBeta Research Previewとし、APIおよび設定形式が変わる可能性を説明している。投稿にある権限プロンプト84%削減は、このREADMEでは裏付けを確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/beamnxw/status/2135543076898718022"]
fetched_at: "2026-12-23T15:24:14.839962+00:00"
---

# Anthropic Sandbox Runtime (srt)

## 出来ること

- 公式READMEによると、srtはCLIまたはライブラリとして任意のプロセスをOSレベルのサンドボックスで実行し、ファイル・ディレクトリの読み書き、ネットワーク通信、Unixソケットへのアクセスを制限できる。違反のリアルタイム監視機能はmacOS向けと説明されている。READMEはコンテナを必要としない軽量なツールと説明する。

## 目的・背景

- READMEは、Claude Code向けに開発された研究プレビュー版で、より安全なAIエージェントの構築に向けた早期のオープンソース公開と説明している。設定形式やAPIは今後変わる可能性がある。

## 依存関係

- READMEが説明するOS別の仕組みは、macOSのsandbox-exec、Linuxのbubblewrap、Windowsの専用ローカルユーザーアカウントとWindows Filtering Platformなど。インストール例はnpmを使う。README抜粋には各OSの追加要件の全容は示されていない。

## 実行条件

- READMEはmacOS、Linux、Windowsそれぞれのサンドボックス方式を記載している。ネットワークは既定で拒否され、許可ドメインを明示する方式。書き込みも既定で拒否され、許可パスを指定する。読み取りは既定で許可されると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`npm install -g @anthropic-ai/sandbox-runtime`でインストールし、`srt echo "hello world"`のようにコマンドを実行する。MCPサーバーに適用する例では、`.mcp.json`のサーバー`command`を`srt`にし、`args`に元のコマンドと引数を置く。その後`~/.srt-settings.json`で`filesystem`の`allowWrite`・`denyWrite`や`network`の許可・拒否ドメインを設定する。これはREADMEに掲載された手順であり、実機での再現確認はしていない。

## 変更履歴

- 2026-12-23: 初回登録
