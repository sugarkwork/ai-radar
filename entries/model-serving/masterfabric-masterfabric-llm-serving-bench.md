---
name: "MasterFabric · LLM Serving Bench"
genre: "model-serving"
url: "https://github.com/masterfabric/masterfabric-llm-serving-bench"
repo: "masterfabric/masterfabric-llm-serving-bench"
license: "unknown"
flags: ["unverified"]
risk_notes: "README記載の数値・結論を独立に再測定したものではありません。READMEでは測定条件や未制御事項をADR 0002に案内していますが、その内容は今回の確認資料に含まれていません。ライセンスはGitHub API上でunknownです。 GitHub APIでライセンスを確認できていません。"
stars: 0
forks: 0
open_issues: 0
size_kb: 2132
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
archived: false
commits_30d: 0
commits_90d: 51
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:16:41.303729+00:00"
---

# MasterFabric · LLM Serving Bench

## 出来ること

- READMEでは、llama.cppのMetal GPU実行・CPUコンテナ実行とApple MLXを比較し、同時リクエスト数、プロンプト長、重み量子化、KVキャッシュ量子化、プロンプトキャッシュ、長文コンテキスト、投機的デコードを測定対象として説明しています。負荷生成スクリプトと結果ファイルを用いたベンチマーク構成です。

## 目的・背景

- ローカルLLMサービングのスループット、初回トークンまでの時間（TTFT）、トークン間レイテンシ（ITL）、メモリ使用量などを、記載されたマシンと実行条件で比較する資料です。READMEの数値や解釈はリポジトリ作者による報告です。

## 依存関係

- READMEに記載された構成では、ベンチマーククライアントにhttpxを使用。MLX側はmlx 0.32.4、mlx-lm 0.32.2（requirements-mlx.txt）です。CPU側はColima上のllama.cppコンテナ、Metal側はHomebrew版llama.cppを使用しています。

## 実行条件

- READMEに記載された主な測定環境はApple M4 Pro（14コア、ユニファイドメモリ24 GB、macOS 27.2.1）。llama.cpp Metalはビルド12359、CPUコンテナは6 vCPU・10 GBで、両方とも4スロット・コンテキスト長16384の設定です。Qwen2.5-1.5B-InstructのGGUF量子化版を主に使い、追加でMLX版や7B・0.5Bモデルも記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSetupでは、bench/loadgen.pyを非同期ストリーミング負荷生成クライアントとして使い、llama.cpp Metalサーバー、Colima上のCPUサーバー、mlx_lm.serverへOpenAI互換APIでリクエストする構成を示しています。MLXサーバーはbench/run_mlx.shで起動・停止すると記載されています。具体的な全コマンドや測定上の制御事項はREADME内のQuickstartおよびADR 0002を参照してください。

## 変更履歴

- 2026-12-26: 初回登録
