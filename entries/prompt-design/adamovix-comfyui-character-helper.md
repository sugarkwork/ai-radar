---
name: "ComfyUI-Character-Helper"
genre: "prompt-design"
url: "https://github.com/Adamovix/ComfyUI-Character-Helper"
repo: "Adamovix/ComfyUI-Character-Helper"
stars: 37
forks: 3
open_issues: 0
size_kb: 13420
language: "Python"
created: "2026-11-15"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123370013277250030"]
fetched_at: "2026-12-25T01:42:16.707922+00:00"
---

# ComfyUI-Character-Helper

## 出来ること

- キャラクター名の補完、髪・目・衣装などの定番タグの入力、フィールド別のタグ編集・候補表示・ランダム選択ができるとREADMEは説明する。フィールドのロックと変更の取り消しに対応し、カンマ区切りのタグ文字列を出力する。候補とランダム選択に使うDanbooruのレーティング上限を設定できる。

## 目的・背景

- Danbooru形式のキャラクタータグを組み合わせて調整するためのノード。作者によると、定番の外見は1,170万件の投稿から条件に合う単独キャラクター画像を集計して作成し、ランダム選択にはタグ付き画像16万件の集合を使用する。画像生成結果の改善度はREADMEでは定量評価されていない。

## 依存関係

- READMEでは通常利用にComfyUIと、同環境に含まれるnumpyが必要とされる。タグデータベースはリポジトリに同梱され、実行時の追加ダウンロードはないとされる。データベースを再構築する場合はpyarrowとnumpyが必要。

## 実行条件

- ComfyUIのカスタムノードとして導入する。対応OSやComfyUIの最低バージョンはREADMEに明記されていない。データベース再構築について作者は約4 GBのダウンロード、約8 GBのRAM、約10分を目安としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI ManagerでCharacter Helperを検索して導入するか、ComfyUI/custom_nodes内で公式リポジトリをgit cloneする。ComfyUIを再起動し、Add Node → utils → prompt → Character Helperから追加する。tags出力をテキスト入力に接続する。example_workflows/character_helper.jsonに例がある。

## 変更履歴

- 2026-12-25: 初回登録
