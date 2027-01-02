---
name: "NSA Post-Quantum Advisory: Certora's Free Smart Contract Inventory"
genre: "article"
url: "https://www.certora.com/blog/nsa-post-quantum-advisory-smart-contract-inventory"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "記事の説明と手順はCertoraによる記述であり、この候補の独立した実行・実用性確認はありません。対象リポジトリのREADMEは、記事のプロンプト・ skill構成・検索手順・評価の限界・MITライセンスと整合しています。検索ヒットは確定所見ではなく、対象範囲にないコードや外部システムは確認できない場合があります。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/tpiliposian/status/2129942275916705856"]
fetched_at: "2027-01-02T09:51:32.234554+00:00"
---

# NSA Post-Quantum Advisory: Certora's Free Smart Contract Inventory

## テーマ

- Certora公式記事が案内する、コードベースやインフラのポスト量子暗号への依存箇所を棚卸しする手順。AIコーディングエージェントへの依頼、スキルとしての導入、検索スクリプトのみの実行方法を説明する。

## 著者の主張

- Certoraは、暗号依存箇所の一覧化、現時点の欠陥と将来の移行対象の区別、移行コードのよくある設計ミスの確認、段階的な移行計画の作成を目的として説明している。記事によれば、検索は16種類のプリミティブ群を手掛かりとして探し、該当箇所は周辺コードを読んで確認する。記事はEVM、Solana、Move、Bitcoin、ブリッジ、ZK検証、カストディやTLS・SSH等を対象例に挙げる。記事掲載の実行方法は、対象リポジトリのルートでエージェントに `Clone https://github.com/Certora/PostQuantumExposureChecker into a temporary directory, read pqc-exposure-check/SKILL.md there, and run the assessment on this codebase.` と依頼する方法、スキルフォルダをエージェントのskillsディレクトリへ置く方法、`bash pqc-exposure-check/scripts/sweep.sh path/to/code` または `--exclude lib` 付きで検索段階のみ実行する方法。

## 裏取り・注意点

- 対象記事とCertora公式GitHubリポジトリのREADMEを照合。READMEもエージェントへのプロンプト、skills配置先、sweep.shの実行例、調査レポートの作成、MITライセンス、検索ヒットは手掛かりで確定所見ではないこと、監査の代替ではないことを記載している。記事・READMEの機能説明は作者側の説明であり、ここでは実行結果や網羅性を独立に検証していない。記事自身も、空の検索結果は対象が存在しない証明ではなく、利用可能なコード・設定・外部情報の範囲が評価範囲を制限すると説明する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Certora公式記事（公開日 2026-12-07）と、記事が案内するCertora公式GitHubリポジトリのREADME。

## 変更履歴

- 2027-01-02: 初回登録
