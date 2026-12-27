---
name: "SpeakLeash Bielik Papers"
genre: "other"
url: "https://github.com/speakleash/bielik-papers"
repo: "speakleash/bielik-papers"
license: "unknown"
flags: ["unverified"]
risk_notes: "レポートの評価値は著者らの評価条件における報告で、一般利用環境での独立再現を示すものではない。言語の収録はその言語での能力や信頼性を保証しない。リポジトリのライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 11
forks: 0
open_issues: 0
size_kb: 3885
language: "unknown"
created: "2025-12-31"
updated: "2026-12-08"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131178043725001169"]
fetched_at: "2026-12-27T23:09:43Z"
---

# SpeakLeash Bielik Papers

## 出来ること

- SpeakLeashが公開するBielikモデル関連論文のリポジトリ。v3.2技術レポートを含み、学習データ構成や評価結果を参照できる。

## 目的・背景

- READMEはBielik Modelsに関連する論文を掲載すると説明している。v3.2レポートのSection 3.1.1には、v3.1/v3.2共通の追加事前学習段階について、準備済みコーパスの言語別データとトークン量が掲載されている。

## 依存関係

- 論文資料のリポジトリであり、閲覧に必要な実行依存関係は記載されていない。

## 実行条件

- 実行可能なソフトウェアではなく論文資料。GitHub上でREADMEとPDFを閲覧できる。

対応言語: レポートは共有追加事前学習段階が56言語を対象とし、これらの言語がpre-trainingおよびSFTに含まれると説明する。言語の収録をモデル能力や信頼できる動作の保証とはしていない。（出典: https://arxiv.org/html/2612.10041）
日本語対応: 日本語はv3.1/v3.2共通の追加事前学習で新たに導入された24言語の一つ。これは学習段階への収録を示し、日本語での性能や信頼性の保証ではない。（出典: https://arxiv.org/html/2612.10041）

## 最短手順

- READMEからv3.2ディレクトリ内の Bielik_11B_v32.pdf を開き、Section 3.1.1「Prepared Corpus and Training Exposure」とTable 1を参照する。掲載される言語別コーパス統計と、モデル能力の実証は区別する。

## 変更履歴

- 2026-12-27: 初回登録
