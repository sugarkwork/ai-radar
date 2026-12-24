---
name: "Redesigning source control at Anthropic"
genre: "article"
url: "https://www.anthropic.com/research/redesigning-source-control"
published: "2026-10-13"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:59.629344+00:00"
---

# Redesigning source control at Anthropic

## テーマ

- エージェントやCIによる高頻度のコード変更を支えるため、AnthropicがGitから社内VCSのScionへモノレポを移行した事例と設計上の考え方。

## 著者の主張

- Anthropicの説明では、Scionは常時オンラインのクライアントを前提とし、履歴照会・merge・rebaseなどをサーバー側に寄せ、必要なディレクトリだけ取得するsparse checkoutやファイルを必要時に実体化するvirtualized checkoutを採用している。記事は、changesetとcontent-addressed blob、派生データ、階層キャッシュなどの仕組みも解説する。Anthropicは自社環境での性能・容量改善を報告しているが、これらは記事内の作者による報告であり、独立測定ではない。

## 裏取り・注意点

- 公式記事本文で設計説明と公開日を確認。Scionは社内向けの仕組みで、Anthropic自身も一般用途のGit代替には適さず、他社への導入は難しいと述べている。記載された数値や効果はAnthropicの環境・報告に基づき、独立実測や他環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Redesigning source control at Anthropic」

## 変更履歴

- 2026-12-24: 初回登録
