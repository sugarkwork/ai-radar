---
name: "MMPose"
genre: "3d-motion"
url: "https://github.com/open-mmlab/mmpose"
repo: "open-mmlab/mmpose"
license: "Apache-2.0"
stars: 8146
language: "Python"
created: "2020-07-08"
updated: "2026-12-22"
forks: 1555
open_issues: 345
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 56136
archived: false
flags: ["unverified"]
risk_notes: "READMEは姿勢推定・3D人体メッシュ復元などを説明しているが、投稿にある「motion tracking」や会話型AIとの組み合わせについて、このREADMEでは具体的な手順や検証を確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136850020859080941"]
fetched_at: "2026-12-27T03:14:03.439697+00:00"
---

# MMPose

## 出来ること

- OpenMMLabのREADMEによると、MMPoseはPyTorchベースの姿勢推定ツールボックスで、2D複数人の人体姿勢推定、手の姿勢推定、顔ランドマーク検出、133キーポイントの全身姿勢推定、3D人体メッシュ復元、ファッションランドマーク検出、動物の姿勢推定などを扱う。複数の学習済みモデルやデータセットに対応すると説明されている。

## 目的・背景

- 研究コミュニティで使われる多様な姿勢解析タスクを扱い、コンポーネントを組み合わせてカスタムの姿勢推定フレームワークを構成できるようにするプロジェクト。投稿では人の動きやデジタルアニメーションの例として紹介されているが、会話型AIと組み合わせた動作生成の具体的な実装手順はREADMEに記載されていない。

## 依存関係

- READMEにはメインブランチがPyTorch 1.8以降で動作するとある。詳細なインストール条件はREADMEからリンクされた公式インストール文書を参照。

## 実行条件

- READMEが明記する条件はメインブランチでPyTorch 1.8以降を使うこと。OS、その他の依存パッケージ、個別モデルの追加条件は添付READMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから公式ドキュメントのInstallationページを開き、対象バージョンのインストールとデータセット準備の案内に従う。READMEでは、詳細をinstallation.mdに案内しており、ここに具体的なコマンド列は含まれていない。

## 変更履歴

- 2026-12-27: 初回登録
