---
name: "MiniMax H3とComfyUIによる3Dガイドを使ったMV制作工程"
genre: "video-gen"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yw3uvf/minimax_h3s_full_potential_has_been_unlocked_full/"
published: "2026-12-29"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2137837097184886847"]
fetched_at: "2026-12-29T18:28:43.561485+00:00"
---

# MiniMax H3とComfyUIによる3Dガイドを使ったMV制作工程

## テーマ

- MiniMax H3とComfyUIを用い、3Dの人物配置とカメラ移動をガイドにして複数人物が登場するミュージックビデオを制作した事例。作者はシーン分割、参照画像、プロンプト、2段階レンダリング、顔修正の手順を公開している。

## 著者の主張

- 作者は、人物ごとに色分けした腕のない簡単な代役を3D空間に置き、640×352・24fpsのガイド動画を出力。プロンプトで各代役と参照画像の人物を対応付け、各人の動作を個別に指定したと説明する。初期の腕脚付き代役では動きがロボット風になったため、簡略化したという。RTX 5090での最終生成は、1280×704・20ステップの第1パスと、1.5倍アップサンプル後に4ステップ・denoise 0.30の第2パスを使用。顔追跡が別人を選ぶ場合はpick_personで修正できるとしている。

## 裏取り・注意点

- unverified：記事と作者のGitHub解説で手順を確認したが、実用性と再現性は未検証。生成時間や改善効果は作者自身の報告であり、独立実測ではない。作者によれば3D Directorは開発途中で、記事で使用したのは初期版。公開された顔修正ワークフローは3Dガイドなしでも実行できると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事：https://www.reddit.com/r/StableDiffusion/comments/1yw3uvf/minimax_h3s_full_potential_has_been_unlocked_full/　作者による制作工程・デモ：https://github.com/vrgamegirl19/VRGDG_CustomNodePack/blob/main/demos/happy-for-a-minute-3d/README.md

## 変更履歴

- 2026-12-29: 初回登録
