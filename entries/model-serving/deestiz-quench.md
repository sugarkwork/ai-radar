---
name: "Quench"
genre: "model-serving"
url: "https://github.com/DeeStiz/quench"
repo: "DeeStiz/quench"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はインストールサイズを4 MBとするが、READMEは9.5 MB downloadと記載。投稿のQwen4速度277 tok/s・734 tok/sは提示されたREADME本文で確認できない。また投稿はM1〜M4を未検証とするが、READMEはM1 Maxについてv0.3.0の誤出力とv0.3.4での修正確認を記載している。 投稿の「4 MB」はREADMEの「9.5 MB download」と食い違う。投稿のQwen4性能値277 tok/s・734 tok/sは、提示されたREADME本文では確認できない。READMEにはM1 Maxでv0.3.0が誤った出力を返し、v0.3.4では試した全prompt chunkで正しい出力になったとの記述があるため、投稿のM1〜M4未検証という説明は更新状況が異なる。性能値は作者側の記載であり、独立実測として扱わない。"
stars: 5
forks: 0
open_issues: 1
size_kb: 26510
language: "C"
created: "2026-12-21"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136123947368255910"]
fetched_at: "2026-12-24T19:34:46.661724+00:00"
---

# Quench

## 出来ること

- Apple silicon Mac上でオープン言語モデルを実行し、端末から質問するか、OpenAIまたはAnthropic API互換サーバーを起動して既存アプリから利用できる。READMEにはモデル一覧・適合メモリ表示、画像入力、対応モデルの一部での音声・動画入力、ツール利用、prompt cache、診断、ベンチマーク等も記載されている。機能・性能の記述はREADMEに基づく。

## 目的・背景

- Mac上でローカルモデルを使うためのCLIおよびアプリ接続用サーバーを提供する。READMEはQuench自体にPythonやXcodeが不要と説明している。

## 依存関係

- モデル取得手順ではHomebrewとHugging Faceの`hf` CLIを使う。Homebrewを使わない場合はリリースアーカイブの展開またはソースビルドに加え、`hf`の導入が案内されている。

## 実行条件

- QuickstartはApple silicon MacとmacOS 26.2以降を要求。READMEではM5 Max・macOS 27でテスト済みとし、M2〜M4およびmacOS 26は未検証ながら動作する見込みと記載。M1 Maxではv0.3.0に誤出力があり、v0.3.4で試験したprompt chunkすべての出力が正しくなったとの記述がある。GGUF形式は非対応で、MLX等の形式を利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`brew install deestiz/tap/quench hf`で導入する。例では`hf download mlx-community/Qwen3.5-4B-4bit --local-dir ~/.quench/models/Qwen3.5-4B-4bit`でモデルを取得し、`quench run Qwen3.5-4B-4bit "Why is the sky blue?"`で実行する。アプリから使う場合は`quench serve Qwen3.5-4B-4bit`を起動し、README記載の互換API設定に接続する。

## 変更履歴

- 2026-12-24: 初回登録
