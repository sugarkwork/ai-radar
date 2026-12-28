---
name: "Kimi K3.1 Pro EXL3のTP8/DCP8構成を追跡するGitHub Issue"
genre: "model-serving"
url: "https://github.com/local-inference-lab/hyperflare-recipes/issues/13"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "性能値、精度保持、テスト合格の記述はIssueの作者による報告であり、この確認では独立検証していない。再現に必要な完全な実行手順や環境構築手順はIssue本文に揃っていない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125576721445384676"]
fetched_at: "2026-12-28T21:40:05.873208+00:00"
---

# Kimi K3.1 Pro EXL3のTP8/DCP8構成を追跡するGitHub Issue

## テーマ

- Kimi K3.1 Pro EXL3 2-bitとDSparkを、8基の96 GB RTX PRO 6000 Blackwell GPU上でTP8/DCP8運用する構成について、関連PRと作者報告の性能・容量・精度保持・テスト結果をまとめた追跡Issue。

## 著者の主張

- 作者は、`--online-mxfp8-scope kda-all`を指定した構成でBF16保持範囲やMXFP8量子化対象を記載し、共有物理KV容量1,018,880 tokens、C4 pooled decode 240.85 tok/s、32K uncached prefill 2,276.7 tok/sなどを報告している。また、クエリ回帰、同時リクエスト、高解像度画像、greedy parityの各qualification gateがすべて合格したと記載している。これらはIssue内の作者報告。

## 裏取り・注意点

- Issue本文には4件のPRとHugging Faceのリリースへのリンクがあるが、ここで確認したのはIssue本文のみ。記載された数値やテスト結果を独立に再測定しておらず、本文には完全な再現手順もない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub Issue #13。2026-11-23公開。

## 変更履歴

- 2026-12-28: 初回登録
