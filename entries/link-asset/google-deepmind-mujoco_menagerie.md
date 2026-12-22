---
name: "MuJoCo Menagerie"
genre: "link-asset"
url: "https://github.com/google-deepmind/mujoco_menagerie"
repo: "google-deepmind/mujoco_menagerie"
license: "unknown"
flags: ["unverified"]
risk_notes: "モデルごとに必要なMuJoCoの最低バージョンとライセンスが異なります。リポジトリ全体に適用できる単一のライセンスはREADMEから確認できません。READMEはモデルの品質改善が継続中で、現状のモデルが必ずしも実機を忠実に再現するとは限らないと説明しています。 GitHub APIでライセンスを確認できていません。"
stars: 4664
forks: 678
open_issues: 91
size_kb: 652772
language: "Python"
created: "2022-09-05"
updated: "2026-12-14"
archived: false
commits_30d: 6
commits_90d: 24
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134303743160283347"]
fetched_at: "2026-12-21T19:28:29.556251+00:00"
---

# MuJoCo Menagerie

## 出来ること

- MuJoCo物理エンジン用に、Google DeepMindが選定したロボットモデルを提供します。モデルにはMJCF定義、メッシュ等のassets、scene.xmlが含まれる構成があり、一部にはMJX対応版もあります。READMEはモデルの品質改善が継続中と説明しています。

## 目的・背景

- MuJoCoではモデリングの選択肢が多く、期待どおりに動かないモデルを作りやすいため、すぐに利用しやすいよう設計されたモデルを集めることが目的です。READMEによれば、実機に忠実なモデルを目指していますが、現状のモデルの品質が十分とは限りません。

## 依存関係

- MuJoCoが必要です。Pythonから使う場合はPyPIのmujocoバインディングをインストールできます。各モデルの最低MuJoCoバージョンは、それぞれのモデルREADMEで確認します。Pythonパッケージを使う場合はmujoco-menagerieをインストールします。

## 実行条件

- README記載の手順では、リポジトリをcloneしてからPython viewerでモデルのscene.xmlを開けます。Pythonパッケージ経由ではモデルの初回ロード時にダウンロードされ、ユーザーごとのキャッシュに保存されます。モデル別の最低MuJoCoバージョンは各モデルREADMEを確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ利用: `git clone https://github.com/google-deepmind/mujoco_menagerie.git` の後、`python -m mujoco.viewer --mjcf mujoco_menagerie/unitree_go2/scene.xml` を実行します。Pythonパッケージ利用: `pip install mujoco-menagerie` の後、Pythonで `import mujoco_menagerie as mm`、`model = mm.load('unitree_go2')` とします。CLIで開く例として `uvx mujoco-menagerie view unitree_go2` もREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
