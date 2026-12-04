---
name: "img2threejs"
genre: "3d-motion"
url: "https://github.com/img2threejs/img2threejs"
repo: "img2threejs/img2threejs"
stars: 22067
forks: 1874
open_issues: 127
size_kb: 45347
language: "Python"
created: "2026-07-15"
updated: "2026-11-28"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 52
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/naka_1717/status/2126643289361436857"]
fetched_at: "2026-11-29T00:36:28.669218+00:00"
---

# img2threejs

## 出来ること

- 参照画像1枚から、プリミティブ、プロシージャルシェーダー、生成ジオメトリを使って対象物を再構成するTypeScript製のThree.js `THREE.Group` factoryを作る。READMEは、生成モデルにピボット、ソケット、コライダーを含む実行時階層を持たせ、アニメーションに使える構成にすると説明している。

## 目的・背景

- フォトグラメトリやメッシュ抽出、ダウンロードしたアート素材ではなく、コードだけで参照画像のオブジェクトを再構成することを目的としている。対象は物体、キャラクター、両者の混合に分類し、キャラクターには解剖学を考慮する経路があるとREADMEに記載されている。

## 依存関係

- 実行モデルはThree.js。READMEはツール用ランタイムとしてPython 3.10以上（標準ライブラリ）を掲げている。

## 実行条件

- Hermes、Claude Code、Codex、OpenCodeでの利用をREADMEが案内している。画像読取やブラウザー操作はホスト側の機能を使う設計で、ネイティブ画像読取、browser MCP、プロジェクトプレビュー、利用者が用意したスクリーンショットを例示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、対象物の参照画像を用意し、対応するエージェント環境からimg2threejsを使って生成すること。生成コードの実例はREADMEのLive demo galleryから確認できる。具体的な導入コマンドは添付されたREADME抜粋では確認できない。

## 変更履歴

- 2026-12-04: 初回登録
