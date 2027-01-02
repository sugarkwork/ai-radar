---
name: "How we built a data ecosystem for AI agents"
genre: "rag"
url: "https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "具体的な仕組み・利用状況・効果はFigmaの著者による社内事例の説明。独立した再現・効果検証は確認していない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/fawadhsdev/status/2139115784156643454"]
fetched_at: "2027-01-02T11:56:29.325486+00:00"
---

# How we built a data ecosystem for AI agents

## テーマ

- Figma社内のデータサイエンス業務で、AIエージェントが業務コンテキストやスキルを共有・利用する仕組み「Data OS」と、データ可視化スキルの構築事例。

## 著者の主張

- 著者は、共有コンテキストをGitリポジトリ内の個人・チーム・組織ディレクトリに整理し、エージェントが順に参照する構成を説明している。共有するコンテキストやスキルは、有用性、重複、機密性、所有者等のメタデータをエージェントが確認し、チームメンバーが承認する。外部に正本がある情報は、ID・説明・タグ・アクセス方法・パスを持つポインターとして登録する。可視化ではcriticスキルを先に作り、良否の例を使って評価基準を整えた後、actorの出力をcriticで評価し、指摘を反映してactorを更新する反復手順を説明。効果や利用状況についても記事内で報告している。

## 裏取り・注意点

- 手順と効果はFigmaの公式ブログ記事および著者の説明に基づく。社内システムの事例であり、記事だけでは一般環境での再現性や報告された効果の独立検証は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Figma公式ブログ: How we built a data ecosystem for AI agents](https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/)

## 変更履歴

- 2027-01-02: 初回登録
