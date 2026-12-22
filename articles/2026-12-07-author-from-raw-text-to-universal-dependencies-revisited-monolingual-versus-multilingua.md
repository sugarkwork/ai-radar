---
name: "From Raw Text to Universal Dependencies Revisited: Monolingual Versus Multilingual Models Using Parameter-Efficient Training"
genre: "article"
url: "https://arxiv.org/abs/2612.10975"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "unverified。記載されたベンチマーク結果や手法の実用性・再現性は独立に確認していない。arXivの要旨では実装・実験の概要を確認できるが、本文の詳細手順までは今回確認できていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135008023235932308"]
fetched_at: "2026-12-21T16:21:22.232081+00:00"
---

# From Raw Text to Universal Dependencies Revisited: Monolingual Versus Multilingual Models Using Parameter-Efficient Training

## テーマ

- 生テキストからUniversal Dependencies形式の解析結果を得る処理を対象に、DeBERTa-v3-largeとパラメータ効率のよいファインチューニング（PEFT）を組み合わせる研究。

## 著者の主張

- 著者らは、カスタムトークナイザー、品詞タグ付け、見出し語化、アダプターモジュールを用いるbiaffine依存構造解析器を含むエンドツーエンドのパイプラインを実装したと述べる。単言語UDツリーバンクでの性能と、言語を事前指定しない言語識別・言語横断アノテーションへの適用可能性を調査し、UDベンチマークで各処理段階における強い単言語精度を得たと要旨で報告している。これらは著者の報告であり、独立測定ではない。

## 裏取り・注意点

- arXivの一次ページで論文タイトル、著者、要旨、提出日を確認。著者らの評価結果の再現や実用性は未確認。公開ページの要旨からは詳細な実行手順、コード配布先、実行条件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.10975

## 変更履歴

- 2026-12-22: 初回登録
