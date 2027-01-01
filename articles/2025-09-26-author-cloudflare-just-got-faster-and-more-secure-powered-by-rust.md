---
name: "Cloudflare just got faster and more secure, powered by Rust"
genre: "article"
url: "https://blog.cloudflare.com/20-percent-internet-upgrade/"
published: "2025-09-26"
flags: ["unverified"]
risk_notes: "性能値（中央値で10 ms短縮、25%向上）やCPU・メモリ使用量はCloudflareが記事内で報告した結果。独立した再測定はこの確認では行っていない。記事公開時点ではFL1の廃止と一部機能の移行が未完了と説明されており、記事中の移行状況は2025年9月時点の記録。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137808250536075504"]
fetched_at: "2027-01-01T01:21:01.835044+00:00"
---

# Cloudflare just got faster and more secure, powered by Rust

## テーマ

- Cloudflareのエッジネットワークで長年使われたFL1を、Rustと社内プロキシフレームワークOxyを基盤とするFL2へ移行した設計と展開の記録。

## 著者の主張

- 著者らは、FL2の厳格なモジュール構成により各モジュールの入出力や処理順を明確にし、対象リクエストに必要な処理だけを実行できると説明する。移行ではFL1とFL2に同じエンドツーエンドテストを実行し、段階的なトラフィック展開と自動判定を行い、未対応の処理はFL1へフォールバックさせたという。Cloudflareの測定では中央値の応答時間が10 ms短縮し、第三者CDN性能テストで25%の性能向上、社内測定でCPU使用量がFL1の半分未満、メモリ使用量も半分を大きく下回ったと報告している。これらは記事著者の報告値。

## 裏取り・注意点

- 記事はCloudflare公式ブログの一次資料で、FL1の構成（NGINX、OpenResty、LuaJIT）、FL2のRust・Oxy採用、モジュール境界、テスト・段階展開・フォールバックの説明を確認できる。記事は社内システムの事例であり、一般向けに配布されるFL2実装や再利用可能な導入手順を示すものではない。性能値の測定条件や独立再測定は本文から十分に確認できず、実用・再現性は未確認。公開時点では一部機能の移行が続いていたと著者らが記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式ブログ「Cloudflare just got faster and more secure, powered by Rust」 https://blog.cloudflare.com/20-percent-internet-upgrade/

## 変更履歴

- 2027-01-01: 初回登録
