---
name: "OpenSkydive"
genre: "agent-framework"
url: "https://github.com/Steelman-Labs/open-skydive"
repo: "Steelman-Labs/open-skydive"
license: "Apache-2.0"
stars: 219
language: "Python"
created: "2026-12-14"
updated: "2026-12-19"
forks: 25
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 396
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はOpenAI Skydiveを「$500」とするが、対象リポジトリのREADMEは「no $200 subscription required」と記載している。投稿の金額主張と公式READMEの記述が食い違う。 投稿はOpenAI Skydiveを「$500」と表現するが、公式READMEは「no $200 subscription」と記載しており、金額が一致しない。投稿の「25言語・ロシア語対応」はParakeetの特定チェックポイント（mlx-community/parakeet-tdt-0.6b-v3）での説明で、README記載の既定チェックポイントは英語対応。公式READMEの記載を確認したもので、実機での動作や効果は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/thegreatest_sv/status/2133137599933956239"]
fetched_at: "2026-12-26T02:53:20.885916+00:00"
---

# OpenSkydive

## 出来ること

- Macで音声指示を受け、OpenAI互換のResponses APIエンドポイントに接続したLLMが計画し、Dexter-1 VLAがマウス操作を実行する。Dexter-1なしではピクセル座標でクリックする。Escapeキー2回で中断でき、不可逆操作には承認を求めるとREADMEに記載。

## 目的・背景

- READMEはOpenAI Skydiveのオープンソース代替として紹介し、モデルは利用者が用意する方式としている。READMEの冒頭には「no $200 subscription required」とある。

## 依存関係

- README記載の導入にはuvが必要で、uvがPython 3.13を導入する。音声認識はMac上で実行。Dexter-1サーバーは任意で、Responses API互換エンドポイントとスクリーンショットを受け付けるモデルが必要。

## 実行条件

- Apple silicon搭載Macが必要。既定の音声モデルはmlx-community/parakeet-tdt-0.6b-v2で英語対応。Parakeetのv3チェックポイントは25の欧州言語（ロシア語を含む）に対応するとREADMEに記載。ほかにGigaAMまたはWhisperのバックエンドを選べる。

対応言語: 音声認識: 既定のParakeetチェックポイントは英語。Parakeet v3の例は25の欧州言語（ロシア語を含む）。GigaAM v4_rnntはロシア語と英語、multilingual_v2_rnntは21言語。Whisper large-v3-turboの例は約99言語。各チェックポイントに依存。（出典: https://github.com/Steelman-Labs/open-skydive）
日本語対応: 音声認識の日本語対応はREADMEで確認できない。言語一覧に日本語がないことだけから非対応とは判断できない。（出典: https://github.com/Steelman-Labs/open-skydive）

## 最短手順

- README記載の手動導入手順：`git clone --recurse-submodules https://github.com/Steelman-Labs/open-skydive.git`、`cd open-skydive`、`uv sync`、`cp .env.example .env`。`.env`を設定して`uv run open-skydive`で起動する。

## 変更履歴

- 2026-12-26: 初回登録
