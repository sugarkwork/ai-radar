---
name: "Kev"
genre: "model-serving"
url: "https://github.com/jaredpalmer/kev"
flags: ["unverified"]
risk_notes: "性能比較はREADMEの報告値。Jevの学習データは不明で、統制された比較ではない。Kev-9Bと27BのMac動作条件は著者も未測定としている。"
repo: "jaredpalmer/kev"
stars: 10951
forks: 774
open_issues: 50
size_kb: 182863
language: "Python"
created: "2026-09-17"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 20
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135729875768025555"]
fetched_at: "2026-12-23T22:26:02.083078+00:00"
---

# Kev

## 出来ること

- Qwen3.5/3.8を基にした判断モデル群。Yes/no、選択肢、スコアの質問を同一リクエストで処理する。TypeSafeのPython SDKをローカルサーバーに接続できるとREADMEは説明する。学習済み重みの利用とラベル付き例による追加学習に対応する。

## 目的・背景

- Jevに似た判断モデルを自分の環境で動かすための実装。Kev-0.8B、4B、9B、27Bがある。27Bは全重みを微調整し、他の3種は固定したベースモデルに小さなアダプターを追加する。性能値は著者の評価であり、Jevの学習条件は不明。

## 依存関係

- Python 3.12または3.13、uv、Gitがローカル起動手順に必要。serve extraを同期する。初回起動時にモデルとアダプターを取得する。PyPIのkevは別パッケージのため、READMEはソースからのインストールを指定する。

## 実行条件

- CUDA、ROCm、Apple SiliconのMLX、CPUの実行経路が記載されている。自動検出は基本的な演算を確認するが、すべてのモデルカーネルは検証しない。Kev-4Bの表記はL40S/H100または32 GB Mac。CPU指定には --device cpu を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順。
```bash
git clone https://github.com/jaredpalmer/kev.git && cd kev
uv sync --extra serve
uv run --extra serve python -m kev.serve --run jaredpalmer/kev-4b --port 8009
```
ブラウザーで試す場合は https://huggingface.co/spaces/jaredpalmer/kev 。重みを固定する場合は --run jaredpalmer/kev-4b@v1.0 を指定する。

## 変更履歴

- 2026-12-23: 初回登録
