---
name: "AniGen: Unified S³ Fields for Animatable 3D Asset Generation"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/AniGen"
repo: "VAST-AI-Research/AniGen"
license: "unknown"
stars: 639
language: "Python"
created: "2026-02-27"
updated: "2026-07-15"
forks: 50
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 99510
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張と掲載例は著者による説明で、独立した動作検証ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132422849327751427"]
fetched_at: "2026-12-26T18:46:22.677099+00:00"
---

# AniGen: Unified S³ Fields for Animatable 3D Asset Generation

## 出来ること

- READMEによると、単一画像を入力し、メッシュ・関節スケルトン・スキニングウェイトを含むアニメーション可能な3Dアセットを生成する。形状・骨格・スキンを共通の空間表現で扱い、まず疎な構造を生成してから詳細な形状と関節構造を生成する。動物、人型、機械などを対象例として挙げている。

## 目的・背景

- 著者は、形状・骨格・スキニングを相互に整合するS³ Fieldsとして同じ空間領域に表現し、関節数が異なるリグにも対応することを設計の狙いとして説明している。READMEは既存の逐次方式との比較やアニメーション品質について著者の実験結果を主張しているが、ここでは独立に検証していない。

## 依存関係

- READMEにはuvまたはpip、PyTorch、spconv、pytorch3d、nvdiffrastなどの依存導入に触れ、CUDA対応wheelをsetup.shが自動選択すると記載。DSINEはtorch.hub経由で実行時に読み込む。4D再構成の追加機能には別途依存関係と外部チェックアウトがあるとされ、詳細はanigen/4drecon/README.md参照。

## 実行条件

- README記載ではLinuxでテスト、NVIDIA GPUメモリ18GB以上が必要で、A800およびRTX 3090で検証済み。CUDA Toolkit 11.8または12.2でテストされ、Python 3.8以上が必要。これらはリポジトリ作者の記載であり、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをサブモジュール込みで取得し、`source ./setup.sh --new-env --all`で環境を作成して依存を導入する。既存のPyTorch環境には`source ./setup.sh --basic`を使用する。READMEには4D再構成の例として`bash anigen/4drecon/run.sh --video clip.mp4`も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
