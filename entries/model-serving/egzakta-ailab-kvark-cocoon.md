---
name: "Kvark Cocoon"
genre: "model-serving"
url: "https://github.com/Egzakta-AILab/kvark-cocoon"
repo: "Egzakta-AILab/kvark-cocoon"
license: "Apache-2.0"
stars: 2
language: "Rust"
created: "2026-12-07"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 13258
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値と再現性の評価はREADMEに記載された作者側の報告で、独立検証は未確認。README記載の対象構成はRTX 3090、RTX 4090、RTX 6000 Ada。RTX 50シリーズBlackwellや大規模ワークステーション構成は0.9.0の対象外とされる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136661287606034823"]
fetched_at: "2026-12-26T09:02:38.335461+00:00"
---

# Kvark Cocoon

## 出来ること

- NVIDIA GPU上でLLM推論を提供するRust製バイナリ。READMEはOpenAI互換およびAnthropic Messages APIクライアント向けの接続、単一利用者・複数利用者のバッチ処理、KVキャッシュ、メトリクス、反復可能性の検査ツールを説明している。README記載の設計では、固定サイズのプロンプト分割、GPU加算順の固定、投機的デコードの一貫性、リクエストごとの乱数分離を使う。

## 目的・背景

- READMEによると、GPU推論サーバーでは同時実行状況による浮動小数点演算順序の変化が、温度0・固定seedでも出力差につながる場合がある。Kvark Cocoonは同一GPU世代内で出力を安定させることを目指す。H200上の比較やデスクトップGPUの性能数値はREADMEに記載された作者側の評価結果であり、独立した実測としては確認していない。

## 依存関係

- READMEはネイティブRustバイナリと内蔵NVIDIA GPUカーネルを説明している。導入手順ではリポジトリをcloneして`scripts/install.sh`を実行する。追加依存関係の詳細は添付READMEだけでは確認できない。

## 実行条件

- README記載の0.9.0対象はRTX 3090 24 GB、RTX 4090 24 GB、RTX 6000 Ada 48 GB。NVIDIA Ampere、Ada、Hopper、Blackwell向けカーネル設計との記述がある一方、RTX 50シリーズBlackwellは0.9.0の対象外と明記されている。OS別の前提条件はREADME内の別資料AGENT_INSTALL.mdに案内されているが、その内容は今回の入力に含まれず未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/Egzakta-AILab/kvark-cocoon.git`で取得し、リポジトリ内で`bash scripts/install.sh`を実行。続けて`cocoon-serve doctor`でGPU等を確認し、例として`cocoon-serve --pull hf://RadixArk/Qwen4-35B-A3B-NVFP4 --profile attested --host 127.0.0.1 --port 8080`で起動する。モデル重みの取得やサーバー起動は実行していない。

## 変更履歴

- 2026-12-26: 初回登録
