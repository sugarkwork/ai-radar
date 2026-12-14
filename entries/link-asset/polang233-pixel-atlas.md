---
name: "Pixel Atlas"
genre: "link-asset"
url: "https://github.com/polang233/pixel-atlas"
repo: "polang233/pixel-atlas"
license: "MPL-2.0"
stars: 61
language: "TypeScript"
created: "2026-11-10"
updated: "2026-11-17"
forks: 6
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 28
size_kb: 10665
archived: false
flags: ["unverified"]
risk_notes: "公開READMEには作業中と記載。実行時にはリポジトリに含まれない約340 MBのアトラスを生成する必要がある。スプライトの利用時は、READMEが説明するKrea 2のライセンス・利用規約と既存キャラクター等への類似に留意。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2121536114129531258"]
fetched_at: "2026-12-14T13:41:07.389650+00:00"
---

# Pixel Atlas

## 出来ること

- 公式READMEによると、1,409,404点の16×16ピクセルアートを色別の8地域に配置したズーム可能な地図を閲覧でき、英語・中国語の題材名や色名・HEX値で検索できる。ワークショップでは色数削減、ライティング、輪郭、パレット変更、Scale2x拡大、RotSprite回転、ヒットエフェクトを適用し、PNGで保存できる。個別保存のほか、最大256点をスプライトシートとmanifest.jsonで一括取得できる。これらはREADMEの説明であり、独立した実機検証ではない。

## 目的・背景

- Angais/pixel-art-atlas-1.4mデータセットのスプライトを色別の地図にまとめ、検索、編集、関連ツールの紹介を提供する独立プロジェクト。READMEは元データセット作者との非提携を明記している。

## 依存関係

- ローカル実行にはNode.js/npmが必要。アトラス生成にはPythonとpipeline/requirements.txt記載の依存パッケージが必要。元スプライトデータはHugging FaceのAngais/pixel-art-atlas-1.4mを使用する。

## 実行条件

- README記載の起動手順は npm install、npm run dev。実行に使うストリーミングアトラス（約340 MB）はリポジトリに含まれず、pipeline/build_atlas.pyでHugging Faceデータセットから生成する。

対応言語: 題材検索は英語・中国語に対応するとREADMEが説明。その他の機能や言語の対応範囲は不明。（出典: https://github.com/polang233/pixel-atlas）
日本語対応: 題材検索の対応言語としてREADMEが明記するのは英語と中国語。日本語検索の対応はREADMEから確認できない。（出典: https://github.com/polang233/pixel-atlas）

## 最短手順

- リポジトリを取得し、npm install、npm run devを実行する。READMEによれば、public/atlas/のアトラスが別途必要で、pipeline/build_atlas.pyで生成する。生成用Python依存関係はpipeline/requirements.txtに記載。README掲載の手順であり、ここでは実行を確認していない。

## 変更履歴

- 2026-12-14: 初回登録
