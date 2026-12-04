---
type: "repo"
name: "cactus-compute/cactus"
genre: "model-serving"
url: "https://github.com/cactus-compute/cactus"
author: "cactus-compute"
source_post: "https://x.com/nahid_pro09/status/2119030921110392842"
sources: ["https://x.com/nahid_pro09/status/2119030921110392842?a=x-kiLrrom_mKcAJekmc&s=46", "https://x.com/nahid_pro09/status/2119030921110392842", "https://cactuscompute.com/blog/mirage", "https://huggingface.co/Cactus-Compute/mirage", "https://huggingface.co/api/models/Cactus-Compute/mirage", "https://github.com/cactus-compute/cactus", "https://api.github.com/repos/cactus-compute/cactus", "https://pypi.org/pypi/cactus-compute/json", "https://x.com/aiaicreate/status/2119433057728135278", "https://huggingface.co/Cactus-Compute/cactus", "https://huggingface.co/Cactus-Compute/cactus/blob/main/README.md"]
first_seen: "2026-11-07"
amplifiers: []
added: "2026-11-09"
flags: ["unverified"]
risk_notes: "モデルの特定端末の速度をこの基盤全体の保証としない。Apache-2.0表記と別モデル/外部コンポーネントの条件を分ける。 当方でインストール・推論・生成・ベンチ再現はしていない。"
repo: "cactus-compute/cactus"
license: "Apache-2.0"
language: "Python"
created: "2026-02-24"
updated: "2026-11-23"
stars: 14898
forks: 1053
open_issues: 12
commits_30d: 27
commits_90d: 100
commit_cadence: "daily"
size_kb: 4874
archived: false
fetched_at: "2026-11-23T21:51:54Z"
last_release: ""
last_release_at: ""
---

# cactus-compute/cactus

## 出来ること

Mirage等のモデルを端末で実行するCactusの推論基盤。PythonパッケージとAPI例を公開。

## 目的・背景

紹介対象は `cactus-compute/cactus`。対象固有の機能・制約の説明は2026-11-08のチェック記録を基にしている。メタ情報は2026-11-09T00:31:08.497081+00:00に公式APIを取得した値。API取得とREADME確認は動作試験ではない。

公式README/モデルカードも取得済み。性能表・デモは配布元の報告として扱い、独立測定へ読み替えない。

fork=false、archived=false。commit数は30日・90日それぞれ100件上限であり、100は100件以上を表す。starsやpushだけで保守品質を保証しない。

## 依存関係

選択したモデル形式と端末・CPU/NPU等の対応バックエンドが必要。

## 実行条件

モデルの特定端末の速度をこの基盤全体の保証としない。Apache-2.0表記と別モデル/外部コンポーネントの条件を分ける。

コード本体の許諾と、基底モデル・同梱素材・外部API・音声/人物等の利用条件は別に確認する。

## 最短手順

1. [公式README](https://github.com/cactus-compute/cactus#readme)で対応版と依存を確認する。
2. 上記の対象固有条件を満たす環境を用意し、配布元の手順を選ぶ。
3. 外部サービスの料金・認証・データ送信とライセンスを確認してから導入する。

本調査では導入・ビルド・起動をしていないため、成功済みのコマンドとしては掲載しない。

## 出典

- @nahid_pro09: https://x.com/nahid_pro09/status/2119030921110392842
- 対象資料: https://github.com/cactus-compute/cactus
- 参照: https://cactuscompute.com/blog/mirage
- 参照: https://huggingface.co/Cactus-Compute/mirage
- 参照: https://huggingface.co/api/models/Cactus-Compute/mirage
- 参照: https://api.github.com/repos/cactus-compute/cactus
- 参照: https://pypi.org/pypi/cactus-compute/json

## 変更履歴

- 2026-11-09: 初回収録用の概要を作成。原チェックと公式メタ情報の取得範囲を区別して記載。実行追試なし。


## 2026-11-09 確認：事前ビルドランタイム

HFのCactus-Compute/cactusは重みではなく実行バイナリの配布。READMEは4.0.0の17ターゲットを列挙し、APIのファイル一覧には4.1.0配布もある。macOS、Linux x86/ARM/RISC-V/MIPS、Windows、Android、iOS/tvOS/watchOS、WASM/WASIが含まれる。CLI、静的ライブラリ、C/C++ヘッダ、Python wheelがあり、iOS等すべてのターゲットにCLI実行ファイルがあるわけではない。

`.cact`モデル重みはNeedle3/Whistle/Mirage等の別repoから取得する。Pythonパッケージは初回にエンジンと重みを取得するので、完全オフライン導入は事前準備が必要。コード・ランタイムのApache-2.0と各モデルの条件を区別する。17種のバイナリを当方が起動検証したという意味ではない。

出典: https://huggingface.co/Cactus-Compute/cactus
紹介投稿: https://x.com/aiaicreate/status/2119433057728135278
