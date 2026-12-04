---
name: "MLX STQ Trainer"
genre: "other"
url: "https://github.com/jasontitus/mlx-stq-trainer"
repo: "jasontitus/mlx-stq-trainer"
stars: 8
forks: 5
open_issues: 1
size_kb: 34277
language: "Python"
created: "2026-11-04"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/realfxw/status/2128157251408130055"]
fetched_at: "2026-12-03T00:21:00.725298+00:00"
---

# MLX STQ Trainer

## 出来ること

- DeepSeek-V4.1向けに、EXL3/STQ/MXFP4の再帰深度学習、Apple Silicon MLXおよびCUDA向けのストリーミングMoE QLoRAエンジン、vLLMサービングプラグインを提供するとREADMEに記載されています。CSV/JSON/chatデータの取り込み、学習の再開、比較、アダプター出力に対応するCLIとPython API、およびローカルのブラウザーUIも案内されています。

## 目的・背景

- READMEでは、UnstableLlama/exl3-qloraを基にした実験的な移植として説明しています。EXL3のMetalデコード、活性化勾配、ストリーミングされた専門家層を備えたDeepSeek V4.1アダプターワークフローを目的に掲げています。記載された学習・評価結果はREADME上のプロジェクト報告であり、独立した検証結果ではありません。

## 依存関係

- READMEは、Apple Silicon向けにMLX、CUDA向けにvLLMを挙げています。標準手順では`uv run exl3-mlx studio`でローカルUIを起動します。詳しい設定や必要条件は、READMEから案内される各ガイドを参照してください。

## 実行条件

- READMEによると、Apple SiliconとCUDAの両方を対象とします。開発プロファイルは明示的に80 GiBのプロセス予算と8 GiBのパック済み専門家キャッシュを設定します。デコード済みキャッシュは起動時にシステム予約分を含め112 GiBの回収可能メモリが必要と記載されています。これらはREADMEの説明であり、環境ごとの動作条件を独立確認したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する標準手順は[standard fine-tuning guide](https://github.com/jasontitus/mlx-stq-trainer/blob/main/SIMPLE_FLOW.md)を参照し、ローカルUIを使う場合は`uv run exl3-mlx studio`を実行することです。詳細なデータ準備や学習設定はガイドを確認してください。

## 変更履歴

- 2026-12-04: 初回登録
