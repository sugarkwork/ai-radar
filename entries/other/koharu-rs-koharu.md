---
name: "Koharu"
genre: "other"
url: "https://github.com/koharu-rs/koharu"
repo: "koharu-rs/koharu"
license: "Apache-2.0"
stars: 7175
language: "Rust"
created: "2025-04-09"
updated: "2026-12-25"
forks: 553
open_issues: 35
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 114301
archived: false
flags: ["unverified"]
risk_notes: "機能・対応形式・対応環境はREADMEの記載に基づく。実機での動作や性能は独立検証していない。README本文が途中で切れているため、記載のない条件は不明。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123703672169287949"]
fetched_at: "2026-12-25T18:50:10.480606+00:00"
---

# Koharu

## 出来ること

- READMEによると、画像・アーカイブ・PDFをプロジェクトとして開き、検出、OCR、翻訳、インペインティングをページまたはプロジェクト単位で実行できる。校正、画像修正用キャンバス、多言語組版、画像・CBZ・PDF・レイヤー付きPSDへの書き出し、読書機能も記載されている。エージェント向けワークフローとMCPサーバーも案内されている。

## 目的・背景

- READMEは、機械学習を使ったローカル優先のマンガ翻訳ワークフローを掲げ、検出、OCR、インペインティング、LLMを組み合わせると説明している。 visionモデルとLLMをローカルで実行してデータをプライベートに保つ、という説明もREADME上の主張。

## 依存関係

- READMEには検出・OCR・インペインティング用モデルと翻訳用モデルの区分があり、ローカルGGUF推論、ホスト型プロバイダー、Ollama、LM Studioなどの選択肢が記載されている。必要なモデルや依存関係は選択する機能・プロバイダーによって異なる。

## 実行条件

- README記載の配布ビルド対象はWindows x64、Apple silicon搭載macOS、Linux x86-64およびARM64。ハードウェアアクセラレーションとしてCUDA、ROCm/HIP、Metal、Vulkanを案内し、CUDA・ROCmはGPUやOS、ドライバー等の条件確認を促している。モデルごとの要件や導入手順の詳細はリンク先資料を参照。

対応言語: READMEはマンガ文字の検出/OCR対象として日本語、中国語、韓国語、英語を記載。翻訳の出力対応言語一覧は提示されたREADME本文から確認できない。（出典: https://github.com/koharu-rs/koharu）
日本語対応: OCRの入力対象として日本語を記載。翻訳出力での日本語対応範囲はREADME本文から確認できない。（出典: https://github.com/koharu-rs/koharu）

## 最短手順

- READMEはリリースページからのビルド取得を案内し、Windowsでは `winget install --id mayocream.koharu`、macOSでは `brew install --cask koharu` を掲載している。インストール要件と初回起動の手順は公式ガイドへのリンク先にある。

## 変更履歴

- 2026-12-25: 初回登録
