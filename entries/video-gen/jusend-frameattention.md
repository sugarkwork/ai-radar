---
name: "Frame Attention"
genre: "video-gen"
url: "https://github.com/JusenD/FrameAttention"
repo: "JusenD/FrameAttention"
license: "unknown"
stars: 19
language: "Python"
created: "2026-10-29"
updated: "2026-12-16"
forks: 1
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3974
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者側の報告で、独立実測ではありません。提示されたREADME本文ではライセンスが確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132681301539037481"]
fetched_at: "2026-12-26T11:47:53.196096+00:00"
---

# Frame Attention

## 出来ること

- 動画拡散モデル向けのフレーム対応スパース注意演算を提供する。選択した動画ブロックでは厳密な注意計算を行い、残りはフレーム間で共有する空間テンプレートを使って再構成する。READMEはPyTorch/Tritonの順伝播・逆伝播カーネルを説明している。

## 目的・背景

- 動画の全ブロックに注意計算を行う代わりに、一部のキー ブロックを厳密に計算し、残りをテンプレートに基づいて近似する設計。READMEにはH100での注意演算ベンチマークとWan2.1動画生成の比較値が掲載されているが、いずれもリポジトリ作者の報告値。

## 依存関係

- READMEの導入手順はリポジトリルートで `pip install -e .` を実行するもの。実装はPyTorch/Tritonカーネルと説明されているが、添付README本文には依存パッケージのバージョン一覧はない。

## 実行条件

- README記載のクイックスタート条件はLinux、Python 3.10以降、BF16対応CUDA GPU。合成入力を使う最小例はモデル重み不要。モデルへの組み込みではBF16 CUDAテンソルを入力し、較正済みテンプレート等を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux環境でPython 3.10以降とBF16対応CUDA GPUを用意し、リポジトリルートから `pip install -e .`、続けて `python examples/minimal.py` を実行する。モデルで使う場合はQ/K/Vを `[batch, heads, tokens, head_dim]` のBF16 CUDAテンソルとしてフレーム、空間ブロック、ブロック内位置の順に並べ、READMEの例に従って `prepare_pattern` と `frame_attention` を呼び出す。

## 変更履歴

- 2026-12-26: 初回登録
