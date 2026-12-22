---
name: "Rebuilding the \"Chain of Trust\": Kimi Vendor Verifier"
genre: "article"
url: "https://www.kimi.ai/blog/kimi-vendor-verifier"
published: "2026-01-22"
flags: ["unverified"]
risk_notes: "評価値と、第三者APIとの性能差に関する説明はKimiの記事内の報告。記事だけでは評価手順の全詳細や独立検証を確認できず、結果の再現性・実用性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OrcaCyberHQ/status/2134951693175648571"]
fetched_at: "2026-12-22T07:54:07.693694+00:00"
---

# Rebuilding the "Chain of Trust": Kimi Vendor Verifier

## テーマ

- Kimi Vendor Verifier（KVV）を使い、オープンソースモデルの推論実装が正しく動作するかを検証する考え方と評価項目を紹介する公式技術記事。

## 著者の主張

- 記事では、APIパラメータ制約とthinking内容の受け渡しを事前確認し、OCRBenchでマルチモーダル処理、MMMU Proで画像入力前処理、AIME2025で長文出力、K2VV ToolCallでツール呼び出しの一貫性とJSON Schema精度を評価する構成を説明している。SWE-Benchはサンドボックス依存のためオープンソース化していないと記載。著者は全評価ワークフローをNVIDIA H20 8-GPUサーバー2台で順次実行し約15時間だったと報告し、ストリーミング、自動再試行、チェックポイント再開にも触れている。

## 裏取り・注意点

- 記事内で確認できるのは評価項目と著者による説明・結果の報告であり、完全な実行手順や独立した再現結果は示されていない。評価値や第三者APIとの性能差は著者の主張として扱う。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kimi公式記事「Rebuilding the \"Chain of Trust\": Kimi Vendor Verifier」および同サイトの公式ブログ一覧に表示された公開日。

## 変更履歴

- 2026-12-22: 初回登録
