---
name: "freeweights"
genre: "model-serving"
url: "https://github.com/JakeATX/freeweights"
flags: ["unverified"]
risk_notes: "実用・再現性未確認。ライセンスはModified Apache License 2.0（Source-Available）とされ、READMEにはClaudeのアクセス禁止および特定企業・関係者の除外条件が記載されている。 GitHub APIでライセンスを確認できていません。"
repo: "JakeATX/freeweights"
stars: 95
forks: 13
open_issues: 1
size_kb: 58
language: "C++"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134907735372173765"]
fetched_at: "2026-12-21T11:47:21.258816+00:00"
---

# freeweights

## 出来ること

- 作者によると、GGUFの重みを変更せず、推論時に拒否方向の成分を直交射影で除去する。`--decensor-strength` で射影の強さを調整できる。効果や速度の測定値は作者の報告で、独立検証は未実施。

## 目的・背景

- 作者は、ローカルモデルの研究・探索を目的に、拒否方向の抽出時に中立的な文章の方向を保護する設計を説明している。能力への影響が完全に排除されることは未確認。

## 依存関係

- READMEの導入手順はllama.cpp、CMake、CUDA有効ビルドを使用する。その他の必須依存関係は添付範囲では不明。

## 実行条件

- GGUFモデルとパッチ適用後のllama.cppを使用する。READMEでは初回に射影マップを抽出し、以後はキャッシュを利用すると説明している。対応OSの完全な一覧は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではllama.cppのクリーンなチェックアウトに `scripts/apply_to_llama_cpp.sh` を適用し、`cmake -B build -DGGML_CUDA=ON && cmake --build build -j` でビルドする。起動例は `./build/bin/llama-server -m /path/to/model.gguf --decensor`。手順は未実行。

## 変更履歴

- 2026-12-22: 初回登録
