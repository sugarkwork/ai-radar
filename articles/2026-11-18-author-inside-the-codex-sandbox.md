---
name: "Inside the Codex sandbox"
genre: "article"
url: "https://openai.com/index/inside-the-codex-sandbox/"
published: "2026-11-18"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/neuronxwhite/status/2123230497430200487"]
fetched_at: "2026-12-24T11:44:46.057036+00:00"
---

# Inside the Codex sandbox

## テーマ

- Codexがコマンドを実行する際のサンドボックス境界、権限プロファイル、OSごとの制限適用を解説する公式技術記事。

## 著者の主張

- 記事は、`:workspace`プロファイルがワークスペース内の書き込みを許可しつつ`.git`や`.codex`を読み取り専用にし、ネットワークアクセスを無効にすると説明する。また、サンドボックスが制限するのは実行中コマンドのアクセスであり、エージェントがローカルの`node_modules/prettier`を書き換え、エディターが保存時にそのパッケージを実行するケースまでは防げない可能性を例示している。記事の対策例には、`.vscode`を読み取り専用にするプロファイル、`codex sandbox`でのコマンド実行、MCPサーバーを専用プロファイルで起動する設定がある。これらは記事に記載された設計説明と設定例であり、独立した実機検証結果ではない。

## 裏取り・注意点

- 公式記事本文で公開日と設定例を確認。記事はサンドボックスの境界と制約を説明しており、エージェントの悪意ある変更をすべて防ぐ保証を示すものではない。投稿文にある他のニュース項目はこの記事の対象外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI公式記事「Inside the Codex sandbox」。

## 変更履歴

- 2026-12-24: 初回登録
