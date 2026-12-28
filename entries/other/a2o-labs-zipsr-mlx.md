---
name: "ZipSR-MLX"
genre: "other"
url: "https://github.com/a2o-labs/zipsr-mlx"
repo: "a2o-labs/zipsr-mlx"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "投稿のv0.2.0に関する性能値は、提示されたREADME中の異なる条件・版の数値と同一条件で照合できないため、投稿者の報告として扱う。README記載のベンチマークも独立検証済みとは扱わない。"
stars: 3
forks: 0
open_issues: 0
size_kb: 1390
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
archived: false
commits_30d: 51
commits_90d: 51
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137502953850482943"]
fetched_at: "2026-12-28T15:15:39.289710+00:00"
---

# ZipSR-MLX

## 出来ること

- Apple Silicon上のMLXで使う、確率的丸めを用いるBF16と4-bit block-128 NF4/Dyn4 AdamW、およびINT8-RTN・UE8M0を使うZipSRMuonを提供する。READMEは2D/3D/4D trunkの永続フットプリントを3.0625 B/parameterと説明し、大規模Embedding向けのrow_v_int8_m圧縮も記載している。これらはREADMEに記載された機能・数値であり、独立測定結果として確認したものではない。

## 目的・背景

- READMEは、Apple Silicon MLXでオプティマイザー状態などのメモリ使用を抑える設計として、masterless BF16と確率的丸め、低bitのAdamW状態、任意のEmbedding圧縮を掲げている。

## 依存関係

- README記載ではPython 3.10以上、MLX 0.30.1以上。Apple Silicon macOSではpipインストール時にmlx>=0.30.1が導入される。任意のC++26拡張にはmacOS arm64でのビルド依存関係があり、mlx-lm連携は追加インストールとして案内されている。

## 実行条件

- READMEはApple Silicon上のMLXを主な実行対象としている。C++26拡張はMLX 0.31以上、pure-Pythonのmetal_py fallbackはMLX 0.30.1以上と記載。Linux/x86_64ではREADMEがNumPy CPU oracle、Z3形式検証、静的チェック等の実行を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`pip install zipsr-mlx` の後、`mlx.core`、`mlx.nn`、`ZipSRAdamWMLX`を読み込み、オプティマイザーを初期化して`mx.compile`内で勾配計算と`opt.update(model, grads)`を行う例を示している。Embedding圧縮には`emb_state_mode="row_v_int8_m"`、C++拡張には`use_cpp_extension=True`を指定する例がある。

## 変更履歴

- 2026-12-28: 初回登録
