---
name: "How we contain Claude across products"
genre: "article"
url: "https://www.anthropic.com/research/how-we-contain-claude"
published: "2026-05-25"
flags: ["unverified"]
risk_notes: "記事内の脆弱性事例、社内テレメトリー、攻撃成功率などの数値はAnthropicによる報告であり、独立検証は確認していない。Claude Codeの挙動や設定は記事公開時点の説明。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:36.158017+00:00"
---

# How we contain Claude across products

## テーマ

- Claude製品におけるエージェントの封じ込めと多層防御。環境、モデル、エージェントが取り込む外部コンテンツの各層を扱う。

## 著者の主張

- Anthropicは、モデル側の防御だけでは不十分で、サンドボックス、仮想マシン、ファイルシステム境界、送信通信制御など環境側の制約を組み合わせるべきだと説明する。具体例として、Claude Codeが起動時にユーザーの信頼確認より先にプロジェクト設定を読み込んでいた問題について、信頼確認後までプロジェクト固有設定の解析と実行を遅らせる修正方針を示す。また、プロジェクトを開く処理、設定の読み込み、ローカルホストのリスナーを外部からの入力と同様に扱うよう勧めている。

## 裏取り・注意点

- Anthropic公式記事に上記の設計説明と手順が記載されているため、記事自体を手順の出典として登録。脆弱性事例やテレメトリー、各種成功率・削減率はAnthropicの説明であり、独立した実測として確認したものではない。記事の公開日を確認済み。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “How we contain Claude across products” — https://www.anthropic.com/research/how-we-contain-claude

## 変更履歴

- 2026-12-24: 初回登録
