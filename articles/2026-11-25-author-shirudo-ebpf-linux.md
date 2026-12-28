---
name: "Shirudo：eBPFで稼働中のLinuxを一時保護するランタイム"
genre: "article"
url: "https://knowledge.iic.hokudai.ac.jp/ai-related/shirudo-ebpf-agent-linux-shield.html"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "ElasticsearchへのJava4Shell対策はOpenAIによる制御テストの報告で、独立した実運用評価は確認していない。記事の一部の仕様説明（.beeパッケージ、TPMによる署名検証など）は、確認したOpenAI資料だけでは詳細を照合できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Awed_Urshy/status/2125378320057692295"]
fetched_at: "2026-12-28T07:38:13.368418+00:00"
---

# Shirudo：eBPFで稼働中のLinuxを一時保護するランタイム

## テーマ

- OpenAIとCiscoが公開したLinux向けオープンソースランタイムShirudoについて、eBPFを使った一時的な脆弱性緩和の考え方を紹介する記事。

## 著者の主張

- 記事は、AIエージェントが脆弱性情報を調べてシールドを作り、正式な修正が適用されるまで稼働中のシステムを保護する構想を説明している。また、Codexが生成したシールドで、稼働中のElasticsearchに対するJava4Shell攻撃を再起動なしに遮断したと報告している。OpenAIの告知も、制御テストでCodex生成シールドが稼働中のElasticsearchへのJava4Shell攻撃を遮断したと述べる。これは開発元によるテスト報告である。

## 裏取り・注意点

- OpenAIの公式発表では、Shirudoはパッチの準備・展開中に稼働中のLinuxシステムを保護するオープンソースランタイムと説明され、eBPFシールドを使う長期目標も記載されている。記事にある実験結果は独立した実運用評価として確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：[北海道大学 知識生成基盤研究部門](https://knowledge.iic.hokudai.ac.jp/ai-related/shirudo-ebpf-agent-linux-shield.html)。概要および制御テストの照合：[OpenAI公式発表](https://openai.com/index/introducing-shirudo/)。

## 変更履歴

- 2026-12-28: 初回登録
