---
name: "ComfyUI Ideogram Edit Canvas"
genre: "image-gen"
url: "https://github.com/Moses2917/ComfyUI-Ideogram-Edit-Canvas"
repo: "Moses2917/ComfyUI-Ideogram-Edit-Canvas"
license: "MIT"
stars: 10
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 28
archived: false
flags: ["unverified"]
risk_notes: "READMEで説明されているのは編集指示の生成までで、Ideogram側での画像編集結果や品質は独立確認されていない。Ideogram本体の利用条件・商用利用条件はこのリポジトリのREADMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ner0__chan/status/2131291245641355395"]
fetched_at: "2026-12-27T20:10:29.201220+00:00"
---

# ComfyUI Ideogram Edit Canvas

## 出来ること

- ボックスを選択・移動・サイズ変更し、その操作をIdeogram向けの編集指示キャプションに変換する。対象の移動、追加、編集、色変更、削除、背景切り抜きなどの操作を扱い、座標は0〜1000の正規化値で出力する。SAM 3などComfyUIのMASK出力を接続する任意機能もある。READMEは、出力を「ready-to-use」なキャプションと説明しているが、Ideogramでの生成結果は確認されていない。

## 目的・背景

- 位置や範囲を言葉で説明する代わりに、ボックス操作を指示に反映し、Ideogramの画像編集用キャプションを作る。READMEによると、LLMや画像認識は使わず、対象の説明はボックス名や利用者の入力に依存する。

## 依存関係

- 追加パッケージは不要。マスク領域の分割にはopencvまたはscipyがインストール済みなら利用する。ComfyUIのMASKを入力でき、READMEではSAM 3、SAM 2、GroundingDINO+SAM、YOLO-seg、BiRefNetなどを例示している。

## 実行条件

- ComfyUIのcustom_nodesにリポジトリを配置し、ComfyUIを再起動してブラウザーをハードリロードする。ComfyUI-Managerからのインストールにも対応。画像はLoad Imageノード接続後に表示され、その他の画像ソースでは一度キューを実行する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerで「Ideogram Edit Canvas」を検索してインストールするか、`ComfyUI/custom_nodes`でREADME記載のgit cloneを実行する。再起動してブラウザーをハードリロードし、`Load Image → Ideogram Edit Canvas → prompt (STRING) → Ideogram text encoder`の順に接続して操作する。

## 変更履歴

- 2026-12-27: 初回登録
