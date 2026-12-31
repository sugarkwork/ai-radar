---
name: "mesh-miser"
genre: "coding-agent"
url: "https://github.com/Patriciadesu/mesh-miser"
repo: "Patriciadesu/mesh-miser"
license: "unknown"
stars: 8
language: "Python"
created: "2026-12-25"
updated: "2026-12-29"
forks: 1
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 12185
archived: false
flags: ["unverified"]
risk_notes: "トークン数や見た目の評価はREADME記載の作者による比較結果。最新ベンチマークは3種類の依頼を各手法3回ずつ実行したものだが、評価はAI判定で人手評価ではなく、見た目の結果にはばらつきがある。元投稿のThree.jsとの比較や「4ラウンド以内」「静的彫像のみ」という主張は、提示されたREADME範囲では確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138507946187276372"]
fetched_at: "2026-12-31T08:32:07.009783+00:00"
---

# mesh-miser

## 出来ること

- READMEによると、AIエージェントがBlender用コードを書いて詳細な3Dモデルを作り、ゲームエンジン、Web、Blenderで開けるGLBを出力する。READMEは物体・乗り物、キャラクター、屋外シーン、部屋を例に挙げている。

## 目的・背景

- READMEでは、エージェントがターンごとに会話全体を読み直すため、細かい反復を重ねるとトークン数が増えると説明している。mesh-miserは少数の大きな作業ターンにまとめ、ビルドツールで複数の問題を一度に報告する方針として紹介されている。

## 依存関係

- READMEにはClaude CodeとChatGPT Codexでの利用例があり、Blender 5のバッジが掲載されている。具体的な追加依存関係は提示されたREADME範囲では確認できない。

## 実行条件

- README記載のベンチマークではBlender 5.3.1を使用。生成物はGLBとされる。READMEの提示範囲から、その他のOSや必要な実行環境の条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のClaude Code手順は `/plugin marketplace add Patriciadesu/mesh-miser` の後に `/plugin install mesh-miser@mesh-miser`。ChatGPT Codexでは `codex plugin marketplace add Patriciadesu/mesh-miser`、続けて `codex plugin add mesh-miser@mesh-miser` とする。導入後の利用方法の詳細は提示されたREADME範囲に含まれていない。

## 変更履歴

- 2026-12-31: 初回登録
