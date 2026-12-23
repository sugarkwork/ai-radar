---
name: "Omnitome"
genre: "rag"
url: "https://github.com/ayumu-ml/Omnitome"
flags: ["unverified"]
risk_notes: "GPU以外の詳細な動作要件、インストールコマンド、外部API利用時の条件は添付READMEでは確認できない。"
repo: "ayumu-ml/Omnitome"
stars: 69
forks: 5
open_issues: 0
size_kb: 69014
language: "JavaScript"
created: "2025-04-01"
updated: "2026-11-21"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122994736575230290"]
fetched_at: "2026-12-23T22:25:23.868906+00:00"
---

# Omnitome

## 出来ること

- PDF、EPUB、DOCX、Markdown、TXTを取り込み、文書を章単位に圧縮して読む。READMEによれば、引用バッジから原文の段落を表示し、出典を確認できない文には点線を付ける。ローカル推論と外部APIの選択肢がある。

## 目的・背景

- 長文を読む際に、要約で失われがちな論旨や物語の文脈を原文と照合しやすくする。作者は約7対1の圧縮を掲げている。圧縮率や内容保持の実用・再現性は未確認。

## 依存関係

- READMEにはTauri v2、Node.js 22 LTS、PyTorch FP16 CUDA、BGE-M3、BGE Reranker v2、Kokoro-82Mの記載がある。ローカル推論の選択肢としてOllamaとLM Studioを挙げている。

## 実行条件

- Windows x64向けv1.1.2を案内。作者はGPUの最低条件をVRAM 4 GBとしている。ローカル推論ではオフライン運用が可能と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのReleasesリンクからWindows x64版を確認する。推論にはOllamaやLM Studioなどのローカルエンジン、または対応する外部APIを選ぶ。文書を取り込み、生成された章の引用バッジをクリックしてResearch Paneで原文を照合する。具体的なインストール・設定コマンドは添付範囲にない。

## 変更履歴

- 2026-12-23: 初回登録
