---
name: "3DSceneBench"
genre: "eval"
url: "https://github.com/PranaLabs/3DSceneBench"
flags: ["unverified"]
risk_notes: "全49シーンはベンチマーク全体の規模。READMEによる公開版miniは7シーンで、残り42シーンは公開予定。全49シーンが取得可能と受け取らないよう注意。"
repo: "PranaLabs/3DSceneBench"
stars: 48
forks: 3
open_issues: 0
size_kb: 528676
language: "Python"
created: "2026-11-13"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 13
commits_90d: 21
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133608172854325608"]
fetched_at: "2026-12-25T02:07:06.515110+00:00"
---

# 3DSceneBench

## 出来ること

- 画像と自然言語のタスクを入力として、コーディングエージェントが構築したMuJoCoシーンを評価する。参照シーンと同じテストを実施し、外観・形状・機能性をそれぞれ0〜100点で採点する。物体の押し動作、扉や引き出しの開閉、ロボットのタスクなどを評価に用いる。

## 目的・背景

- 見た目が似ていても、容器の内部が埋まっている、引き出しが家具に衝突するなど、シミュレーション上の問題があり得る。3DSceneBenchはこうした機能上の差を参照室との比較で測る。著者によれば全体は7カテゴリ、49シーン、14,219物体、471タスク、36,871テストで構成される。公開版miniには各カテゴリから1シーンずつ、計7シーンと参照室が含まれる。提出物はscene.xml、メッシュ、テクスチャで、流体・軟体・布を含む場合はnonrigid.jsonも使用する。

## 依存関係

- Docker、Git、uv、Harbor CLI 0.23.0、huggingface_hubを使用する。Harborアカウントと、Meta独自ライセンスのDINOv3へのアクセス権を持つHugging Faceアカウントが必要とREADMEに記載されている。シーン形式はMuJoCo。

## 実行条件

- READMEの要件はLinuxまたはmacOS、Docker、GPU不要。Shared OfficeとPipe Maintenance Roomの採点にはDocker用メモリ16 GB、全7シーンには48 GBが目安。ディスクは約45 GB。エージェント実行は1シーン最大3時間で、その後に採点する。小規模シーンの採点は約15分、全7シーンは約1日が目安。各シーンの出力トークン予算は最大1,000万で、超過すると0点になる。Apple Siliconではx86-64コンテナのエミュレーションにより低速になるため、著者はDocker DesktopのRosetta有効化を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvとDockerを用意し、Hugging FaceでDINOv3へのアクセスを申請する。リポジトリを取得してルートに移動し、README記載の順に実行する。
```bash
git clone https://github.com/PranaLabs/3DSceneBench
cd 3DSceneBench
uv tool install harbor==0.23.0
uv tool install huggingface_hub
harbor auth login
harbor download pranalabs-ai-team/3dscenebench-mini@v4.0.0
```
取得後は3dscenebench-mini/に7つのタスクフォルダが置かれる。タグとリビジョンの対応はharbor version list pranalabs-ai-team/3dscenebench-miniで確認できる。

## 変更履歴

- 2026-12-25: 初回登録
