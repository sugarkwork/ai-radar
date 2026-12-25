---
name: "Sabi-Noema-1.5"
genre: "coding-agent"
url: "https://huggingface.co/sabicap/sabi-noema-1.5"
model: "sabicap/sabi-noema-1.5"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿のRX 9070 XT・Windows＋Vulkanでの速度は投稿者の実測報告であり、公式READMEの測定値とは区別する。GGUFは別リポジトリで配布される。公式READMEでは未改修の推論エンジンが2周目を省略すると説明しているが、投稿者のGGUFでは未改修版がテンソル数不一致で起動しなかったと報告されている。未改修版の挙動は一律に断定できない。対応自然言語は不明。"
downloads: 2600
likes: 418
created: "2026-11-20"
updated: "2026-12-16"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133529722709815484"]
fetched_at: "2026-12-25T04:45:01Z"
---

# Sabi-Noema-1.5

## 出来ること

- Qwen3.8-27Bを基にした文章生成・コーディング・ツール呼び出し向けモデル。公式説明では、中間層を再度通すLoopRes（R=2）を採用する。画像・動画入力は対応するサーバー設定で有効化できる。

## 目的・背景

- 作者はテスト、出力確認、修正を繰り返す長時間のエージェント作業を重視して学習したと説明する。公式評価表ではTerminal-Bench 2.1が78.7、ベースモデルが73.0。LiveCodeBench v6は87.4対90.3、IFBenchは79.3対83.7で、すべての指標が改善したわけではない。DOOMのMIPS向け移植に9.73時間を要した事例は、2時間の制限を解除した作者の報告。

## 収録ファイル

- BF16のSafetensors重み12分割、設定・トークナイザー、チャットテンプレート、FP32のLoopResアダプター、vLLMプラグイン、SGLang用パッチ、セットアップスクリプト、LICENSEを収録。llama.cpp向けGGUFと専用パッチは sabicap/sabi-noema-1.5-GGUF で別途配布。

## 実行条件

- 公式READMEはBF16＋画像系重みを約55 GBと記載。vLLMでは同梱プラグイン、SGLangでは指定コミットへのパッチを使用する。llama.cppの手順は別配布のGGUFとパッチを使い、コミットcbe28bb3cを指定。ネイティブ文脈長は256Kとされるが、必要なメモリは文脈長や実行設定によって変わる。Windows＋Vulkanの動作は投稿者の報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEではBF16を `hf download sabicap/sabi-noema-1.5 --local-dir ./sabi-noema-1.5` で取得し、`bash ./sabi-noema-1.5/scripts/setup_loopres.sh vllm` または `sglang` を指定して起動する。`--verify-only` は起動・LoopResログ・スモークテストの確認用。vLLMではアーキテクチャと23個のアダプターテンソルの読み込みをログで確認する。起動後はlocalhost:8000/v1のOpenAI互換APIを利用できると説明されている。

## 変更履歴

- 2026-12-25: 初回登録
