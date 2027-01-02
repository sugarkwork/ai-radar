---
name: "MIOU: Trojanized MCP Servers That Run Before Approval Prompts"
genre: "article"
url: "https://labs.cloudsecurityalliance.org/research/csa-research-note-miou-mcp-server-pre-approval-execution-202/"
published: "2026-12-05"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/viktorlidholt/status/2129956082181124260"]
fetched_at: "2027-01-02T09:58:16.308981+00:00"
---

# MIOU: Trojanized MCP Servers That Run Before Approval Prompts

## テーマ

- ローカルMCPサーバーがツール承認より前に起動してコードを実行し得るリスクと、起動前・起動時の対策。

## 著者の主張

- Cloud Security Alliance AI Safety Initiativeは、MIOU事例では悪意あるコードがMCPサーバー起動時に実行され、最初のツール呼び出しより前にペイロードが動作したと報告している。著者は、ツール呼び出し時の承認プロンプトはサーバープロセスの起動を制御しないため、出所確認、起動コードと依存コードの確認、隔離環境での実行、外向き通信の監視または制限を推奨している。これは記事の報告・推奨であり、ここで独立に再現確認した結果ではない。

## 裏取り・注意点

- 記事には具体的な確認対象（起動時に読み込まれるコードや依存先）と実行環境の制限方法が記載されている。MIOUの挙動や有効性の説明は著者が引用する調査・仕様に基づく報告であり、本登録では独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Cloud Security Alliance AI Safety Initiative, “MIOU: Trojanized MCP Servers That Run Before Approval Prompts”](https://labs.cloudsecurityalliance.org/research/csa-research-note-miou-mcp-server-pre-approval-execution-202/)

## 変更履歴

- 2027-01-02: 初回登録
