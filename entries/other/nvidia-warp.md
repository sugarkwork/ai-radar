---
name: "NVIDIA Warp"
genre: "other"
url: "https://github.com/NVIDIA/warp"
repo: "NVIDIA/warp"
license: "Apache-2.0"
stars: 8058
language: "Python"
created: "2022-03-18"
updated: "2026-12-22"
forks: 832
open_issues: 675
commits_30d: 98
commit_cadence: "daily"
commits_90d: 100
size_kb: 223270
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137091187903459773"]
fetched_at: "2026-12-27T23:22:48.415696+00:00"
---

# NVIDIA Warp

## 出来ること

- Python関数をCPUまたはGPUで実行するカーネルコードへJITコンパイルする。物理シミュレーション、ロボティクス、ジオメトリ処理などのプリミティブを備え、PyTorch、JAX、Paddleを使う機械学習パイプラインに組み込める。READMEには100万粒子の重力シミュレーション例がある。

## 目的・背景

- GPU加速シミュレーション、ロボティクス、機械学習向けのPythonフレームワークとして紹介されている。

## 依存関係

- 基本インストールは `pip install warp-lang`。例やUSD関連機能向けの追加依存関係は `pip install "warp-lang[examples]"` で導入する。

## 実行条件

- Python 3.11以上。WindowsとLinuxの配布wheelはCPU実行とCUDA加速に対応し、macOS版はCPU実行に対応するがMetal加速には非対応。PyPIおよびnightlyのLinux・Windows wheelでCUDAを使う場合、CUDA Toolkit 13.4、NVIDIA R580系列以降のドライバー、Turing（sm_75）以降のGPUが必要。CUDA 12環境向けにはGitHub Releasesの `+cu12` wheelまたはCUDA 12でのソースビルドが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install warp-lang` でインストールする。
2. READMEのQuick Start例のように `warp` と `numpy` を読み込み、`@wp.kernel` でカーネル関数を定義する。
3. `wp.array` でデータを用意し、`wp.launch` でカーネルを実行する。例では100万粒子の位置・速度を作成し、重力計算を100回実行する。

## 変更履歴

- 2026-12-27: 初回登録
