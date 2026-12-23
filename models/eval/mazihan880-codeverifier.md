---
name: "CodeVerifier"
genre: "eval"
url: "https://huggingface.co/mazihan880/CodeVerifier"
model: "mazihan880/CodeVerifier"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "対象HFページの本文は取得できず、モデルカードの詳細は不明。公式GitHub READMEの重みリンクは MichaelErchi/CodeVerifier を指すが、論文は mazihan880/CodeVerifier を記載。両者の重みの同一性は未確認。推論時の必要VRAM・対応自然言語・日本語対応は確認できない。"
downloads: 0
likes: 1
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2133987911204806943"]
fetched_at: "2026-12-23T09:38:00Z"
---

# CodeVerifier

## 出来ること

- 作者によると、コード状態から判定、理由、修正に関係する行範囲を生成する。候補コードの選別や学習時の報酬信号に利用できる。論文の9Bモデルの二値判定精度は87.67%、教師のQwen3.5-397B-A17Bは85.37%と報告されている。LiveCodeBenchの最初の8テストを通過した不正解例では、1回の判定が追加8テスト相当の検出率を示したという。最終テストの成功を保証するものではない。

## 目的・背景

- 大量のコード候補や途中の編集状態に対し、最終テスト前のフィードバックを得るための生成型検証モデル。実行結果と成功した修正の情報を学習に利用する。

## 収録ファイル

- 公式GitHub READMEには2B・4B・9B向け学習設定、構造化判定のスキーマ、学習スクリプト、テスト、ms-swiftが記載されている。これらは関連する学習コードの構成であり、対象HFリポジトリのファイル一覧は未確認。

## 実行条件

- 作者はチェックポイントがHugging Face Transformers形式に従うと説明している。関連学習コードはPythonと同梱のms-swiftを使用する。READMEの環境構築例はUnix系シェル向け。推論に必要なハードウェア要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の論文では、課題とコード状態を入力し、理由・関連行範囲・判定を得る。判定を候補の絞り込みに使い、最終候補は実際のテストで確認する。公式GitHub READMEには学習環境の構築とSFT・RVPGの起動手順がある。対象HFモデル固有の推論コードは確認できていない。

## 変更履歴

- 2026-12-23: 初回登録
