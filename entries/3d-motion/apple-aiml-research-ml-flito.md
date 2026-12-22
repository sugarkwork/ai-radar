---
name: "FLiTo"
genre: "3d-motion"
url: "https://github.com/apple-aiml-research/ml-flito"
flags: ["unverified"]
risk_notes: "作者報告の速度は入力画像から3D Gaussianへの変換に限り、背景除去と保存を含まない。人物・動物の品質は汎用物体より低いと作者が説明している。ライセンスは取得済みメタデータでは不明。PBRメッシュは開発中のプレビュー。 GitHub APIでライセンスを確認できていません。"
repo: "apple-aiml-research/ml-flito"
stars: 434
forks: 17
open_issues: 0
size_kb: 310302
language: "Python"
created: "2026-12-15"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134835109295776200"]
fetched_at: "2026-12-21T10:46:33.489341+00:00"
---

# FLiTo

## 出来ること

- 画像から視点依存の外観を持つ3D Gaussianやメッシュを生成する。1ステップ・4ステップの生成器と教師モデルを提供。PBR材質付きメッシュ生成はオプション。

## 目的・背景

- LiToのトークンを生成するモデルを蒸留し、画像から3Dへの生成を高速化する。READMEでは1ステップモデルがB200で0.2秒、M5 Maxで3.2秒と報告されている。50個のObjaverse物体の平均で、背景除去と保存は測定対象外。

## 依存関係

- Pixi 0.82.0、Python 3.11、PyTorch 2.9.1。LinuxではCUDA 12.8と対応NVIDIAドライバーを使用。macOSのデモはMLXを使用。ml-litoとml-flitoは同名のlitoパッケージを含むため環境を分ける。

## 実行条件

- デモはmacOS 14以降のApple silicon、またはNVIDIA GPU搭載Linux。学習はLinux。Linux向け設定はA100、H100、B200用で、作者はB200でテスト済みと記載。入力画像は518×518で学習されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サブモジュール込みで取得する。
```sh
git clone --recurse-submodules --single-branch https://github.com/apple-aiml-research/ml-flito.git
cd ml-flito
```
Linuxのデモ専用環境では以下を実行する。
```sh
PIXI_ENV=infer bash env/setup.sh
pixi run -e infer python demos/flito/fastapi_flito_demo.py --port 8000
```
macOSでは以下を実行する。
```sh
bash env/setup_mac.sh
pixi run python demos/flito/fastapi_flito_demo.py --port 8000
```
ブラウザーでポート8000に接続する。リモート環境ではSSHポート転送を使用する。

## 変更履歴

- 2026-12-22: 初回登録
