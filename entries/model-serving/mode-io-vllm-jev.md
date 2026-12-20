---
name: "vLLM Jev"
genre: "model-serving"
url: "https://github.com/mode-io/vllm-jev"
flags: ["unverified"]
risk_notes: "高並列・低遅延は構成依存。READMEの動画比較は単一動画・24問・各1台のA800による作者報告で、モデル読み込み時間を除く。Windows CPUは実験段階で、CUDAや画像・動画の対応を示すものではない。"
repo: "mode-io/vllm-jev"
stars: 955
forks: 30
open_issues: 2
size_kb: 36083
language: "Python"
created: "2026-09-24"
updated: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2134642645376893284"]
fetched_at: "2026-12-20T21:55:16.554027+00:00"
---

# vLLM Jev

## 出来ること

- 対応するJev系チェックポイントをHTTPで提供し、質問と候補回答からラベルと各候補の確率を返す。Choice、Noul、Scoreに対応。画像・短い動画の入力はモデルと実行環境による。RadixFlowは共有プレフィックス処理を調整する実験機能で、既定では無効。

## 目的・背景

- Jev系モデルの構造化判断をサービングするための実装。LinuxではvLLMのバッチ処理、KVキャッシュ、スケジューリングなどを利用する。作者はValenの動画質問24件でPyTorch参照経路5.31秒、vLLM Jev 1.22秒、選択回答の一致24件と報告している。

## 依存関係

- LinuxのCUDA導入例ではuvを使用。Apple SiliconではMLXまたはPyTorch MPSを利用する。Windows CPUではモデルに応じてPyTorch CPUまたは固定バージョンのGGUFランタイムを使用し、依存環境を分離する。

## 実行条件

- LinuxのNVIDIA GPU、macOS 15以降のApple Silicon、実験的なWindows x64 CPUの手順が記載されている。対応モデルと入力形式は環境ごとに異なる。Windowsは列挙された24のテキスト・JSONチェックポイントに限定される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxではリポジトリのディレクトリで `uv pip install '.[cuda]'` を実行し、`vllm-jev serve ZefanCai/Open-Jev-2B` で起動する。初回はモデルを取得・準備し、以降は準備済みチェックポイントを再利用する。

## 変更履歴

- 2026-12-20: 初回登録
