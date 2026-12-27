---
name: "Qwen4-35B-A3B AX8860 llama.cpp版"
genre: "model-serving"
url: "https://huggingface.co/AXERA-TECH/Qwen4-35B-A3B-AX8860-llama.cpp"
model: "AXERA-TECH/Qwen4-35B-A3B-AX8860-llama.cpp"
license: "不明（モデルページで確認できず）"
downloads: 15747
likes: 3
created: "2026-12-04"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "投稿の数値（数学209.5、コード168、中文Q&A101.8 tok/s、最大3.43倍）は、確認時点のREADMEにある数値（数学219.3、コード168.3、中文Q&A94.4 tok/s、最大3.32倍）と一致しない。READMEは48 GiB CMM・LPDDR5X-7500のAX8860Pでの測定を主表に記載し、64 GiB A256S Kitの値は別に記載している。投稿の各値をA256S Kitで測定したという主張は投稿者の記述として扱う。ライセンス条件は確認できず不明。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137072652124635544"]
fetched_at: "2026-12-27T23:38:58Z"
---

# Qwen4-35B-A3B AX8860 llama.cpp版

## 出来ること

- 配布者のREADMEによると、Qwen4-35B-A3BをAX8860/AX8860P上でllama.cppとNPU向けDFlash2投機的デコードを使って実行でき、テキストと画像入力、最大256Kコンテキスト、OpenAI互換サーバーに対応します。これらの機能・性能は配布者の説明および測定報告です。

## 目的・背景

- AX8860系NPU搭載機で大規模モデルをローカル実行するためのGGUF配布物と実行スクリプトです。README掲載の主ベンチマークはAX8860P、48 GiB CMM、LPDDR5X-7500で実施したと記載されています。

## 収録ファイル

- READMEではモデルGGUF、実行用スクリプト、設定ファイルなどを案内しています。Hugging Faceのファイル一覧を参照してください。

## 実行条件

- README記載の要件はAX8860またはAX8860P開発ボード、SDK V0.9.0以上です。READMEはV0.12.0での実機確認を記載。実行には対応するAXERAランタイム/NPU環境と、この配布物に対応したllama.cpp/ggml-axeraが必要です。標準的なllama.cpp forkでは読み込めないNVFP4形式などの固有要件があります。

対応言語: モデルカードのメタデータは中国語（zh）と英語（en）を列挙。これは日本語非対応を示す根拠ではなく、利用可能な入力・出力言語全体は一次資料で明確に確認できず。（出典: https://huggingface.co/AXERA-TECH/Qwen4-35B-A3B-AX8860-llama.cpp/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の例では `hf download AXERA-TECH/Qwen4-35B-A3B-AX8860-llama.cpp --local-dir Qwen4-35B-A3B` で取得し、ディレクトリに移動後 `sh run.sh -s 8080` で単一ユーザー向けサーバーを起動します。長文や並列利用向けの環境変数例、ベンチマーク再現用 `sh bench.sh` もREADMEにあります。実用・再現性は利用環境に依存し、独立確認していません。

## 変更履歴

- 2026-12-27: 初回登録
