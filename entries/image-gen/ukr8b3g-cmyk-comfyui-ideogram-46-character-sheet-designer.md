---
name: "Ideogram 4.6 Character Sheet Designer"
genre: "image-gen"
url: "https://github.com/ukr8b3g-cmyk/ComfyUI-Ideogram-46-Character-Sheet-Designer"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は13種類と述べるが、READMEは14種類のビューと明記している。本文はREADMEの14種類に合わせた。 コード・画像の利用条件はREADMEが参照するLICENSE・NOTICEの内容を今回確認できていない。モデルの利用条件も別途確認が必要。左右非対称の細部は生成後の確認を作者が推奨している。 GitHub APIでライセンスを確認できていません。"
repo: "ukr8b3g-cmyk/ComfyUI-Ideogram-46-Character-Sheet-Designer"
stars: 51
forks: 5
open_issues: 1
size_kb: 7033
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2133340386693115983"]
fetched_at: "2026-12-25T08:56:35.887934+00:00"
---

# Ideogram 4.6 Character Sheet Designer

## 出来ること

- キャラクター画像1枚から14種類のビューを選び、多視点設定画を1枚にまとめるComfyUIカスタムノード。正面の表情6種類の一覧も生成できる。全身四面図、頭部、左右の特徴や服装などを指定できる。

## 目的・背景

- 映像制作などでキャラクターの外見を複数方向から参照するための設定画を作る。左右の指定はキャラクター本人の左右を基準とする。作者は側面・斜め・背面で細部の位置を確認するよう案内している。

## 依存関係

- Ideogram 4.6 devのComfyUI用モデルを別途用意する。例では拡散モデル、qwen3vl_8bのテキストエンコーダー、flux2-vaeを使用する。標準版にLoRAは不要。TurboTime版では指定LoRAを別途用意する。

## 実行条件

- Ideogram4Schedulerとideogram4 CLIP種別に対応したComfyUIが必要。作者は0.48.0で確認したと記載。他のカスタムノードや追加Pythonパッケージは不要とされる。高解像度ではより多くのVRAMが必要になる場合がある。作者の生成時間はRTX 5060 Ti 16 GB等でモデル読み込み済みの測定であり、環境や設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布ZIPをComfyUI/custom_nodes/に展開するか、そのディレクトリで公式リポジトリをgit cloneする。モデルを各フォルダーに配置し、ComfyUIを再起動してブラウザーを更新する。example_workflows/の標準版JSONをキャンバスに読み込み、Load Imageに正面のキャラクター画像を設定する。Standard · 5 views、Auto、Instruction JSON、12ステップで実行する。出力の左右や細部を確認する。

## 変更履歴

- 2026-12-25: 初回登録
