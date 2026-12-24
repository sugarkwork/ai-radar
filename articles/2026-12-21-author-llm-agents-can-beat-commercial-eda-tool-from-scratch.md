---
name: "LLM Agents Can Beat Commercial EDA Tool from Scratch"
genre: "article"
url: "https://arxiv.org/abs/2612.35488"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "PPA、DRC、実行時間などの性能値は論文著者による報告であり、独立した再現・実機確認は未確認。投稿文の「全面跑赢」等は対象条件に依存するため、論文の評価範囲を超えて一般化しない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2135939231050850505"]
fetched_at: "2026-12-24T10:13:38.744882+00:00"
---

# LLM Agents Can Beat Commercial EDA Tool from Scratch

## テーマ

- LLMエージェントが既存のEDAエンジンに依存せず、配置・配線アルゴリズムを実装して物理設計ツールを作れるかを検討する論文。

## 著者の主張

- 著者らは、エージェントがPPAと検証フィードバックを使ってC++ツールを開発し、7つのRISC-V設計についてOpenROADと商用フローを5つのPPA指標で上回ったと報告。14ケース中12ケースでセットアップタイミングを満たし、未見設計で共有コードと手順書を活用した評価や、オープンウェイトモデルへのコード移転も報告している。これらは論文著者による評価結果。

## 裏取り・注意点

- arXivの論文本体で題名、著者、提出日、要旨を確認。要旨は評価対象と結果を記載しているが、この確認では独立再現や実機での動作を確認していない。数値は著者報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv: https://arxiv.org/abs/2612.35488

## 変更履歴

- 2026-12-24: 初回登録
