---
name: "MeshTailor"
genre: "3d-motion"
url: "https://github.com/khelevaster-ship-it/MeshTailor"
repo: "khelevaster-ship-it/MeshTailor"
license: "MIT"
stars: 44
language: "JavaScript"
created: "2026-11-24"
updated: "2026-12-25"
forks: 8
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 39987
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者の説明に基づき、独立した実用性・再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132860734430191982"]
fetched_at: "2026-12-26T08:37:11.415353+00:00"
---

# MeshTailor

## 出来ること

- ブラウザー上で、3Dモデルから切り出した衣服を新しい体型に合わせたり、切り出した衣服を元に平面パネルから新しい衣服を作成して着せたりできる。布として設定した衣服はドレープし、ブーツやバックルなどSolidに設定した部品は形状を保つ。衣服の穴の補修、手動調整、衣服の書き出しにも対応するとREADMEに記載されている。機能説明は作者の記述であり、独立検証は未確認。

## 目的・背景

- 作者はMeshShearsで一体化したキャラクターの衣服や小物を分離し、MeshTailorで衣服を新しい体に合わせて再構成・フィットする一連の作業を想定している。READMEではMeshTailor単体での手動フィットや、切り出した衣服から新しい衣服を作る方法も説明している。

## 依存関係

- READMEに記載されたブラウザー版は、配布コピーを展開してindex.htmlを開く方法でオフライン利用できる。追加の依存関係は提示されたREADME範囲では確認できない。

## 実行条件

- 公式READMEによると、GitHubのCodeからDownload ZIPでコピーを取得・展開し、index.htmlを開いて実行する。人体と衣服などの入力形式として.glb、.gltf、.obj、.fbx、.stl、.ply、およびそれらを含む.zipが記載されている。オンライン版もREADMEに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ブラウザー版を開くか、GitHubからZIPを取得して展開しindex.htmlを開く。2. 体のモデルと衣服などのパーツを読み込む。対応形式は.glb、.gltf、.obj、.fbx、.stl、.ply、またはそれらを含む.zip。3. パーツを手動で体に合わせるか、ClotheまたはNew garment from this cutを使って衣服を作成・フィットする。4. 必要に応じて布の物理設定や手動修正を行い、書き出す。これらはREADME記載の手順で、再現性は独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
