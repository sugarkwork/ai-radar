---
name: "Code execution with MCP: Building more efficient agents"
genre: "mcp-server"
url: "https://www.anthropic.com/research/code-execution-with-mcp"
published: "2025-11-04"
flags: ["unverified"]
risk_notes: "トークン削減率（150,000から2,000、98.7%）などの数値は記事中の例・著者の説明であり、独立実測としては確認していない。PIIのトークナイズ例を含むが、実装上の保証や安全性を別途検証したものではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:27:19.367636+00:00"
---

# Code execution with MCP: Building more efficient agents

## テーマ

- MCPツールをコード実行環境から扱い、ツール定義や中間結果がモデルのコンテキストを消費する問題に対処する設計パターン。

## 著者の主張

- Anthropicの記事は、接続済みMCPサーバーのツールをファイルツリー上のコードAPIとして表し、必要な定義だけを読ませる方式を説明する。例ではTypeScriptのラッパーからMCPツールを呼び出し、実行環境側で大きな結果をフィルタ・変換してから必要な情報だけをモデルに返す。ループや条件分岐、状態のファイル保存、再利用コードのSkills化も例示している。著者はトークン量やレイテンシの削減、データをモデルのコンテキストに通さない処理上の利点を挙げる一方、生成コードを実行する際にはサンドボックス、リソース制限、監視が必要としている。

## 裏取り・注意点

- 記事はAnthropic Engineeringの一次資料で、公開日は2025-11-04。記事内の構成例・コード例は説明用であり、特定の配布物や実装の動作確認を示すものではない。削減率などの数値およびプライバシー上の効果は著者の説明として扱い、独立実測や保証とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “Code execution with MCP: Building more efficient agents” — https://www.anthropic.com/research/code-execution-with-mcp

## 変更履歴

- 2026-12-24: 初回登録
